---
name: fortran-module-refactor-plan
description: Plan a refactor of a large GEOS-Chem (or any Fortran/OpenMP) module such as aerosol_mod.F90, carbon_mod.F90, sulfate_mod.F90, or other GeosCore modules - abstracting #ifdef blocks (TOMAS, RRTMG, APM, MODEL_GEOS, MODEL_CESM, BPCH) into private helper routines, reducing clutter and unused variables, improving performance by hoisting loop-invariant work out of OpenMP loops, and improving readability. Use when asked to refactor, clean up, restructure, modernize, speed up, or write a refactoring plan for a Fortran module, especially when the user wants a staged zero-diff (bit-for-bit) plan they will implement by hand.
---

# Fortran Module Refactor-Planning Method

How to write a refactoring plan for one large Fortran module in GEOS-Chem (`GeosCore/*_mod.F90`) or a similar Fortran/OpenMP codebase. This documents the *method*, not a snapshot of results. Re-read the module fresh each time, because line numbers, variables and callers drift.

By default this is a planning task. Write the plan and do not edit source code unless explicitly asked: the user implements the changes by hand, one phase at a time.

## Defaults (confirm with the user only if the request says otherwise)

- **Staged:** zero-diff phases come first, each verified by a difference test, so they can target `dev/no-diff-to-benchmark`. Output-changing bug fixes and round-off optimizations go in a final, separately labeled phase or PR (`dev/X.Y.Z`).
- **Same file, same public API.** Split big routines into private helpers inside the module. Propose splitting the module into new modules only if asked, since that drags in CMake and `USE` edits in other files.

## Step 1: Inventory

Read the whole module (in chunks for 3000+ lines). Then collect:

- Routine boundaries and sizes: `grep -nE '^\s*(SUBROUTINE|FUNCTION|END SUBROUTINE|END FUNCTION)'`.
- Every preprocessor directive: `grep -nE '^\s*#(if|ifdef|ifndef|else|elif|endif)'`. Note the ones that sit in declarations, pointer setup or nullify blocks, and especially **inside an `!$OMP` directive continuation**, which is fragile.
- Every `!$OMP PARALLEL DO` and what loops enclose it. Count how many parallel regions open per call: an OMP region inside `DO wavelength / DO species` loops is a fork/join multiplier.
- Unused locals: for each declared local, `sed -n '<start>,<end>p' file | grep -ciw NAME`. A count of 1 means it is declared and never used. Look hard for **automatic arrays sized by the grid** (`REAL :: TMP(State_Grid%NX,NY,NZ)`). Unused ones still cost stack on every call.
- Module variables and public data: grep the **whole repo** (`git grep -nw NAME -- '*.F90'`) for outside users before proposing that anything be made `PRIVATE` or deleted. Note that GEOS, CESM and WRF host models may use names this repo cannot see, so tell the user to check them.
- Callers of each public routine and the arguments they actually pass. Unused dummy arguments and `OPTIONAL` arguments used without `PRESENT()` are common.
- Implicit-SAVE traps: `LOGICAL :: FIRST = .TRUE.` without `SAVE`.
- Comments and messages that name the wrong module (`ThisLoc`), dead `IF (RC /= ...)` checks, and wrong `INTENT`s (e.g. an `RC` declared `INTENT(IN)` that the caller tests).
- Inside `#ifdef` blocks for host models you cannot build (`MODEL_GEOS`, `MODEL_CESM`): look for undeclared variables and other compile errors that nobody has caught.

## Step 2: Classify every proposed change

Mark each change **zero-diff** or **output-changing**. The traps that make an innocent-looking change not bit-for-bit:

- Reassociation: `a*b*c/d` evaluated left to right differs from `a*(b*c/d)`. Factoring a shared sub-expression into a local is zero-diff only if the local holds exactly a sub-expression the original computed *first*.
- `x / a` → `x * (1/a)` (precomputed reciprocal) changes round-off.
- Merging an `IF (g == 1)` special case into `FRAC*a + (1-FRAC)*b` with FRAC=0 is not exact when `a` is Inf/NaN, and the compiler may not fold it.
- Moving a calculation out of a loop is zero-diff **only** if the identical expression is computed with identical inputs.
- Fixing an index that "works by coincidence" (e.g. `NRH+1` where `NRHAER+1` is meant and both equal 5) is zero-diff today. Say so explicitly.

## Step 3: Look for these refactor patterns

**`#ifdef` abstraction**
- Move each `#ifdef` body into a private helper. Either wrap the whole helper in one `#ifdef` and leave a single `#ifdef` pair at the call site, or put the `#ifdef`/`#else` inside one helper (TOMAS vs non-TOMAS variants of the same step).
- If a helper indexes `State_Chm%...` directly, the conditionally declared pointers (and their `#ifdef`'d `=> NULL()` lines) go away.
- Loop indices used only by `#ifdef` code (e.g. `PRIVATE(IR)` under `#ifdef RRTMG`) become helper locals, which removes the `#ifdef` from inside the OMP directive.
- Near-duplicate blocks that differ only in range or fallback (standard vs RRTMG wavelength searches) become one helper that takes the ranges and fallbacks as arguments.

**Performance (mostly zero-diff)**
- Move `IF (.not. InChemGrid) CYCLE`-style guards to the **top** of the loop body, ahead of lookup-table gathers and zeroing.
- Hoist work that depends only on (I,J,L) — relative humidity, `EXP` calls, LUT bin searches, `GET_*` calls — out of wavelength and species loops. Compute it in one parallel pre-pass into local arrays.
- Hoist work that depends only on species-database constants (radii, densities, bin assignments) into `Init_*`, replacing per-box `IF/ELSE IF` searches with a precomputed map.
- Move `IF (FIRST)` blocks into `Init_*` when their inputs are available at init time.
- Fuse adjacent trivial copy loops. Parallelize large whole-array `= 0` assignments.
- Fusing an outer species loop into the parallel region cuts fork/join but changes the memory stride. Recommend measuring with the `vtune-hotspot-comparison` skill instead of asserting a speedup.
- Repeated identical sub-expressions inside a box can become box-local scalars (zero-diff if the expression is identical).

**Readability**
- Use pointer aliases for deep derived-type paths (`AM => State_Chm%AerMass`, when the component is a `POINTER`). Prefer them over `ASSOCIATE` inside `!$OMP` regions, which has had gfortran bugs.
- Split giant routines into named per-step helpers (per aerosol type, PM computation, diagnostics). Prefer per-box helpers called from one parallel loop to multiple parallel loops.
- Collapse diagnostics copy-pasted per wavelength (WL1/WL2/WL3 × branch) into: compute the value once, then a `SELECT CASE` stores it.
- Use small elemental helpers for repeated guards (e.g. `MERGE(1.0_fp, x, x == 0.0_fp)`).
- Remove dead commented-out code, but keep science rationale comments.
- Merge duplicate file-read loops that differ only in an index range. Add `IOSTAT` to `READ`s.

## Step 4: Write the plan

Use phases, each one commit or a few, and each verified before the next:

0. **Baseline:** reference build and runs, timers, VTune profile.
1. **Clutter removal:** unused variables, dead code, wrong messages and `INTENT`s.
2. **One-time work moved to `Init_*`.**
3. **`#ifdef` bodies moved to helpers:** use a table with columns current block → new routine → notes.
4. **Performance:** loop-invariant hoisting, `CYCLE` placement, loop fusion.
5. **Readability:** aliases, routine splits, diagnostics, API honesty (interface changes need caller edits; list the callers).
6. **Output-changing fixes and round-off optimizations:** a separate PR. State whether each fix changes GCClassic output or only latent or other-host behavior.

Cite `file:line` for each item, but describe a repeated pattern once rather than listing every line. Include a **Verification** section covering:

- Compiles for every `#ifdef` path: Debug and Release, plus `-DTOMAS=y -DTOMAS_BINS=15`, `-DRRTMG=y`, `-DAPM=y` and any other relevant switch, via `test/integration/GCClassic/integrationTest.sh -t compile` (after `conda deactivate`).
- Short runs plus `test/difference/diffTest.sh` (bit-for-bit for zero-diff phases).
- `test/parallel/GCClassic/parallelTest.sh` after any OpenMP change.
- Timing comparison: `gcclassic_timers.json` and VTune.
- Host-model paths that cannot be built here (MODEL_GEOS, MODEL_CESM): flag them for the GMAO or CESM maintainers.

Related skills: `openmp-collapse-schedule-audit` (for the new or changed loops) and `vtune-hotspot-comparison` (to confirm the speedups).
