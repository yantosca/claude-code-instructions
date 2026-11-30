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

Read the whole module (in chunks for 3000+ lines). For a module of roughly 5000+ lines (e.g. `carbon_mod.F90` at 9,300), one reader runs out of context. Instead:

1. Map the routine boundaries yourself (see the first bullet below). Also grep callers and public-data users across the repo yourself, since that spans files.
2. Split the module by line range into about three contiguous sections at routine boundaries. Spawn one parallel reviewer per section, each told to read **every line** of its range and given the checklist below and the Step 2 traps. Ask for terse bullets with line numbers under fixed headings: `#ifdef` inventory, clutter, duplication, performance, bugs, zero-diff traps. Tell them to verify every claim with grep and to mark anything unverified.
3. **Spot-check each reviewer's headline claims with grep before putting them in the plan.** That means each bug, each "never called", and each "always zero". Their mistakes come back sounding as confident as their findings.

Then collect:

- Routine boundaries and sizes: `grep -nE '^\s*(SUBROUTINE|FUNCTION|END SUBROUTINE|END FUNCTION)'`.
- Every preprocessor directive: `grep -nE '^\s*#(if|ifdef|ifndef|else|elif|endif)'`. Note the ones that sit in declarations, pointer setup or nullify blocks, and especially **inside an `!$OMP` directive continuation**, which is fragile.
- Every `!$OMP PARALLEL DO` and what loops enclose it. Count how many parallel regions open per call: an OMP region inside `DO wavelength / DO species` loops is a fork/join multiplier.
- Unused locals: for each declared local, `sed -n '<start>,<end>p' file | grep -ciw NAME`. A count of 1 means it is declared and never used. Look hard for **automatic arrays sized by the grid** (`REAL :: TMP(State_Grid%NX,NY,NZ)`). Unused ones still cost stack on every call.
- Module variables and public data: grep the **whole repo** (`git grep -nw NAME -- '*.F90'`) for outside users before proposing that anything be made `PRIVATE` or deleted. Note that GEOS, CESM and WRF host models may use names this repo cannot see, so tell the user to check them.
- Callers of each public routine and the arguments they actually pass. Unused dummy arguments and `OPTIONAL` arguments used without `PRESENT()` are common.
- Implicit-SAVE traps: `LOGICAL :: FIRST = .TRUE.` without `SAVE`.
- Comments and messages that name the wrong module (`ThisLoc`), dead `IF (RC /= ...)` checks, and wrong `INTENT`s (e.g. an `RC` declared `INTENT(IN)` that the caller tests).
- Inside `#ifdef` blocks for host models you cannot build (`MODEL_GEOS`, `MODEL_CESM`): look for undeclared variables and other compile errors that nobody has caught.
- **Dead code that compiles fine:**
  - Routines with no caller, or whose only call is commented out. Grep `CALL NAME` and `NAME(`, then exclude comment lines.
  - Branches gated by a local initialized to a constant and never reassigned (`LOGICAL :: SGCOAG = .FALSE.`).
  - Module arrays that are only allocated, zeroed and read, so they are always zero.
  - Code paths reachable only in a configuration that cannot run, e.g. a function that calls `ERROR_STOP` for that simulation type.

  In old modules this can be the largest single win.
- Work and memory spent only for debug or verbose output: arrays zeroed and written every step but read only under `Input_Opt%Verbose`. Gating them on Verbose is zero-diff for model output.
- Library routines called inside a hot loop that recompute a constant on every call, such as a machine-epsilon loop in a root finder.
- Loops whose trip count grows with run length, e.g. `DO WHILE (T > 24) T = T - 24`.
- A `USE MODULE` with no `ONLY` clause in another file that uses nothing from the module.
- Kind and precision traps: `DEXP`/`DLOG` applied to `REAL(fp)` values (these fail with `USE_REAL8=OFF`), and default-real literals or `REAL*4` locals in double-precision code. Fixing them changes output, so they belong in the last phase.

## Step 2: Classify every proposed change

Mark each change **zero-diff** or **output-changing**. The traps that make an innocent-looking change not bit-for-bit:

- Reassociation: `a*b*c/d` evaluated left to right differs from `a*(b*c/d)`. Factoring a shared sub-expression into a local is zero-diff only if the local holds exactly a sub-expression the original computed *first*.
- `x / a` → `x * (1/a)` (precomputed reciprocal) changes round-off.
- Merging an `IF (g == 1)` special case into `FRAC*a + (1-FRAC)*b` with FRAC=0 is not exact when `a` is Inf/NaN, and the compiler may not fold it.
- Moving a calculation out of a loop is zero-diff **only** if the identical expression is computed with identical inputs.
- Fixing an index that "works by coincidence" (e.g. `NRH+1` where `NRHAER+1` is meant and both equal 5) is zero-diff today. Say so explicitly.
- `(AVO/a)/(AVO/b)` is not `b/a`, and `x*K/(K+F)` is not `x` when F=0. Keep such expressions verbatim when merging duplicates.
- Hoisting `EXP`/`LOG` out of a vectorized loop can change the last bit, because the vector math library (SVML/libmvec) and scalar libm may differ by 1 ulp. Debug builds don't vectorize, so require a **Release** difference test.
- Caching a factor such as `AVO/MW` in a module variable can change results under Intel's default `-fp-model fast`, even when it is bit-for-bit under strict IEEE. Run the difference test with both ifort and gfortran.
- Single-precision literals (`3600.0`, `1.e-30`) and `REAL*4` locals give single-precision results. Adding `_fp` changes output.
- Removing a term that is always zero is zero-diff (`x + 0 == x`), but keep the remaining operand order.
- Hoisting a reduction such as `SUM(...)` out of a parallel loop is zero-diff only if nothing inside the loop writes its inputs.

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
- Look for whole-grid reductions inside a per-box loop, e.g. `SUM(Spc(n)%Conc)` with no `(I,J,L)`. The cost grows with the square of the grid size, and it is often a bug as well. Hoisting the reduction is zero-diff; making it per-box changes output.
- Look for pure functions called more than once per box with the same arguments, and for invariant `Input_Opt` tests and species-database lookups inside per-box accessors. Cache the result, or move the work into init.
- Pair routines that sweep the grid one after the other through an intermediate module array (an "out" step writes a conversion array that an "in" step reads) can often be fused into one per-box pass. That removes the module array.

**Readability**
- Use pointer aliases for deep derived-type paths (`AM => State_Chm%AerMass`, when the component is a `POINTER`). Prefer them over `ASSOCIATE` inside `!$OMP` regions, which has had gfortran bugs.
- Split giant routines into named per-step helpers (per aerosol type, PM computation, diagnostics). Prefer per-box helpers called from one parallel loop to multiple parallel loops.
- Collapse diagnostics copy-pasted per wavelength (WL1/WL2/WL3 × branch) into: compute the value once, then a `SELECT CASE` stores it.
- Use small elemental helpers for repeated guards (e.g. `MERGE(1.0_fp, x, x == 0.0_fp)`).
- Remove dead commented-out code, but keep science rationale comments.
- Merge duplicate file-read loops that differ only in an index range. Add `IOSTAT` to `READ`s.

**Duplication**
- Look for BC/OC, PI/PO and per-species twins that differ only in a few ids, arrays or literals. List the exact differences before proposing a merged helper. A difference that looks like a bug (`MASS = x` in one twin, `MASS = MASS + x` in the other) is kept behind a flag in the zero-diff merge and fixed in the last phase.
- Look for blocks copied N times that differ only in `(id, index)`, and replace them with a small helper or a loop over an id table built at init.
- Hard-coded rate and yield tables can become `PARAMETER` arrays. Keep each literal or expression exactly as written.

## Step 4: Write the plan

Use phases, each one commit or a few, and each verified before the next:

0. **Baseline:** reference build and runs, timers, VTune profile.
1. **Clutter removal:** unused variables, dead code, wrong messages and `INTENT`s.
2. **One-time work moved to `Init_*`.**
3. **`#ifdef` bodies moved to helpers:** use a table with columns current block → new routine → notes.
4. **Performance:** loop-invariant hoisting, `CYCLE` placement, loop fusion.
5. **Readability:** aliases, routine splits, diagnostics, API honesty (interface changes need caller edits; list the callers).
6. **Output-changing fixes and round-off optimizations:** a separate PR. State whether each fix changes GCClassic output or only latent or other-host behavior. For science bugs in specialty code (APM, TOMAS, complex SOA, SVPOA), name who has to sign off, such as the Aerosols WG or the original authors, rather than presenting the fix as settled.

When dead code is a large share of the module, phase 1 is mostly deletion. Put a table of what is dead and the grep evidence for each item at the top of that phase. Mention moving a large `#ifdef`-only body (e.g. all the TOMAS emission code) into its own module only as an optional separate PR, because it breaks the same-API default.

Cite `file:line` for each item, but describe a repeated pattern once rather than listing every line. Include a **Verification** section covering:

- Compiles for every `#ifdef` path: Debug and Release, plus `-DTOMAS=y -DTOMAS_BINS=15`, `-DRRTMG=y`, `-DAPM=y` and any other relevant switch, via `test/integration/GCClassic/integrationTest.sh -t compile` (after `conda deactivate`).
- Short runs plus `test/difference/diffTest.sh` (bit-for-bit for zero-diff phases), on **Release as well as Debug**. CI builds Debug only.
- One run with `verbose: true` if any change gates work on Verbose, and a `-DUSE_REAL8=n` compile if the module has kind or precision issues.
- `test/parallel/GCClassic/parallelTest.sh` after any OpenMP change.
- Timing comparison: `gcclassic_timers.json` and VTune.
- Host-model paths that cannot be built here (MODEL_GEOS, MODEL_CESM): flag them for the GMAO or CESM maintainers.

Related skills: `openmp-collapse-schedule-audit` (for the new or changed loops) and `vtune-hotspot-comparison` (to confirm the speedups).
