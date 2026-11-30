# claude-code-instructions

Reusable [Claude Code](https://claude.com/claude-code) working methods for the GEOS-Chem
model ecosystem — GEOS-Chem Classic, GCHP, and GCPy.

Packaged as a Claude Code plugin so it can be installed on any machine and shared with the
GEOS-Chem Support Team.

## Skills

| Skill | What it covers |
| --- | --- |
| `geos-chem-benchmark-review` | Review a GCClassic/GCHP version-comparison benchmark and trace a difference back to the PR that caused it |
| `geos-chem-newsletter-outline` | Draft the outline for the next GEOS-Chem newsletter issue |
| `geos-chem-publications-lookup` | Pull current GEOS-Chem publications from Google Scholar and resolve DOIs via Crossref |
| `gcpy-add-python-version` | Add a new Python version to GCPy, through to the conda-forge feedstock |
| `gcpy-feedstock-pr` | Land a PR on the `geoschem-gcpy` conda-forge feedstock and verify it on the channel |
| `openmp-collapse-schedule-audit` | Audit Fortran/OpenMP loops for `COLLAPSE(n)` and `SCHEDULE` fit |
| `vtune-hotspot-comparison` | Compare ref vs dev VTune hotspot profiles and attribute timing changes to OpenMP loops |
| `sphinx-docs-validation` | Audit a Sphinx/ReadTheDocs tree for build warnings and hygiene issues |
| `docs-vs-code-validation` | Check whether docs and CHANGELOG still match what the code does |
| `claude-md-release-audit` | Re-verify a `CLAUDE.md` against the code after a version release |
| `fortran-module-refactor-plan` | Plan a staged, zero-diff-first refactor of a large Fortran module (`#ifdef` abstraction, clutter, performance, readability) |

## Install

```bash
/plugin marketplace add yantosca/claude-code-instructions
/plugin install geos-chem-methods
```

Update with `/plugin marketplace update geos-chem-methods`, which pulls the latest
`main` from GitHub.

To hack on the skills themselves, add the marketplace from a local clone instead —
edits then take effect without a push:

```bash
/plugin marketplace add ~/repos/claude-code-instructions
/plugin install geos-chem-methods
```

## Always-on rules

`Git-commit-message-style.md` and `Markdown-style.md` are not skills. They apply to every commit and every piece of Markdown, so they belong in context permanently rather than waiting on a trigger. Wire them in once per machine:

```bash
mkdir -p ~/.claude
echo '@~/repos/claude-code-instructions/Git-commit-message-style.md' >> ~/.claude/CLAUDE.md
echo '@~/repos/claude-code-instructions/Markdown-style.md' >> ~/.claude/CLAUDE.md
```
