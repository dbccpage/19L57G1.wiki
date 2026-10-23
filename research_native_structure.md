# Research reference: native_structure

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 4 / 8 |
| Test files / statically named test definitions | 1 / 16 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/native_structure/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/README.md):

> AuthorityEffect: None.  Plan D of the foundations roadmap: structure on
> native transitions.  Every statement here is about one state space and one
> step: the sealed passage state and step, and the native paths of
> `research/native_bridge`.  This tree consumes both read-only and writes
> nothing outside this directory.
>
> - **Cells.**  A swap exchanges two adjacent events only where, at the
>   actual state the prefix reaches, both orders reach the same state.  Cells
>   are the equivalence closure of swaps.  They relate parallel lists, are
>   permutations, whisker on both sides, and compose horizontally.  The
>   sealed frame commutations are swap generators.  Two parallel native
>   loops at genesis, one in the budget and one in the license, are *not*
>   related by any cell.  So cells are finer than parallelism.  `Cell` is a
>   proposition.  Since 2026-09-24 a proof-relevant calculus sits over it:
>   a cell is a sequence of swap positions, vertical composition is strictly
>   unital and associative, interchange holds up to the declared exchange of
>   distant swaps, and the thin quotient is `Cell`.  Two different cells
>   share their endpoints even modulo that exchange.
> - **Boundaries.**  Chains on native states, edges and two-step squares are
>   read through integer cochains.  The boundary of a square's boundary
>   vanishes for every 0-cochain exactly when the square commutes.
>   Boundary cancellation *is* verified commutation.
> - **Cost.**  Path cost is additive.  A cost with a potential telescopes
>   and is closed on commuting squares.  A closed cost is invariant under
>   cells, and a nonzero cycle excludes a potential.  The budget change has
>   the budget as its potential; the count of state-changing steps has none.
>   That count is nevertheless closed on every commuting square (proved
>   2026-09-24; the declared battery had found no failure before), so it
>   is a closed cost that is not exact.
> - **Descent.**  The native core (every field but budget and license) is
>   an observer through which every event except column refinement and
>   column creation descends.  Those two read budget or license in their
>   guards, and a proved witness shows each failing.
> - **A declared symmetry.**  Renaming occurrence tokens is an action.  An
>   injective renaming commutes with the step and with replay.  It is
>   therefore a commuting self-translation in the sense of `native_bridge`,
>   and it transports invariant costs.  A non-injective renaming does not
>   commute.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/run.py) | Write the deterministic receipt of the finite mirror. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/verify.py) | Local pins, tests, typing and an explicitly named Lean report scope. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/CLAIMS.md): Claims
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/README.md): native_structure; What it establishes; Checks

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [structure.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/structure.py) | Exact finite mirror of the native structure theorems. Names: bounds, commutes, d_square, budget_delta, writes, path_cost, square_report, telescoping_report, descent_report, act_state, act_event, equivariance_failures, frame_report, receipt |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ResearchNativeStructure.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure.lean)
- [lean/ResearchNativeStructure/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/AxiomReport.lean)
- [lean/ResearchNativeStructure/Boundary.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Boundary.lean)
- [lean/ResearchNativeStructure/CellData.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/CellData.lean)
- [lean/ResearchNativeStructure/Cells.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Cells.lean)
- [lean/ResearchNativeStructure/Closed.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Closed.lean)
- [lean/ResearchNativeStructure/Descent.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Descent.lean)
- [lean/ResearchNativeStructure/Symmetry.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Symmetry.lean)

## Test source map

- [tests/test_structure.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/tests/test_structure.py): 16 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/README.md)
- [SEALED_PINS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/SEALED_PINS.json)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/SOURCE_MANIFEST.json)
- [TREE_CONTRACT.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/TREE_CONTRACT.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/evidence/receipt.json)
- [input.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/input.json)
- [lean/ResearchNativeStructure.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure.lean)
- [lean/ResearchNativeStructure/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/AxiomReport.lean)
- [lean/ResearchNativeStructure/Boundary.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Boundary.lean)
- [lean/ResearchNativeStructure/CellData.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/CellData.lean)
- [lean/ResearchNativeStructure/Cells.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Cells.lean)
- [lean/ResearchNativeStructure/Closed.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Closed.lean)
- [lean/ResearchNativeStructure/Descent.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Descent.lean)
- [lean/ResearchNativeStructure/Symmetry.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/ResearchNativeStructure/Symmetry.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/lean/lean-toolchain)
- [mypy.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/mypy.ini)
- [pytest.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/pytest.ini)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/run.py)
- [structure.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/structure.py)
- [tests/test_structure.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/tests/test_structure.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_structure/verify.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
