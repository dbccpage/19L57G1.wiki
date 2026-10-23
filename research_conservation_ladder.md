# Research reference: conservation_ladder

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 4 / 7 |
| Test files / statically named test definitions | 1 / 14 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/conservation_ladder/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/README.md):

> AuthorityEffect: None.  Plan E of the foundations roadmap: a conditional
> conservation theorem whose conserved quantity is constructed from a
> symmetry.  Every hypothesis is stated, and each essential one has a
> counterexample.  Integer arithmetic only; no library of analysis is used,
> by the author's choice of 2026-09-23.
>
> 1. **Stepwise implies pathwise.**  For any step function, a quantity
>    preserved by every step is preserved along every actual-step path of
>    `research/native_bridge`.  This rung is conditional and supplies no
>    conserved quantity.
> 2. **Exact first derivatives.**  Polynomial expressions are evaluated over
>    dual numbers (`ε² = 0`).  The dual coefficient is *exactly* the
>    syntactic directional derivative.  That is the only sense of
>    differentiation used.
> 3. **A variational interface.**  The following are all supplied:
>    - integer configurations and histories;
>    - a two-point weight, and an action that sums it along a history;
>    - admissible variations that move one interior point by `εv`.
>
>    The dual coefficient of the varied action is the stationarity equation.
>    So "stationary under every admissible variation" and "satisfies the
>    stationarity equation" are the same condition, proved.
> 4. **Symmetry to charge.**  A generator `ξ` is a symmetry when the weight's
>    dual coefficient along the generated flow vanishes.  If the weight is
>    invariant and the history is stationary, the charge `D₂L·ξ` is
>    conserved.
> 5. **A worked instance.**  The central weight is invariant under rotation
>    for every integer coefficient `c`.  Its charge is
>    `2(x₀y₁ - y₀x₁)`, which is not constant on edges.  The history
>    `q_{k+1} = (2-c)q_k - q_{k-1}` is stationary, and the charge is
>    constant along it and along every path of its step system.
> 6. **Each premise is needed.**
>    - Drop the symmetry (a potential on one coordinate): the charge moves
>      along that weight's own stationary history.
>    - Drop stationarity: it moves along an arbitrary history.
>    - A generator that is not a symmetry (a constant shift, once `c ≠ 0`):
>      it is refused.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/run.py) | Write the deterministic receipt of the finite mirror. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/verify.py) | Local pins, tests, typing and an explicitly named Lean report scope. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/CLAIMS.md): Claims
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/README.md): conservation_ladder; The ladder; Checks

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [ladder.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/ladder.py) | Exact finite mirror of the conservation ladder. Names: Dual, Var, Const, Add, Mul, Neg, var, const, add, mul, neg, sub, sq, evaluate, evaluate_dual, ddir, central, slots, first, second, d1, d2, rot, shift, charge, next_point, aniso_next, history, varied_action_du, bounds, grid, exactness_report, invariance_report, conservation_report, nonstationary_report, receipt |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ResearchConservationLadder.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder.lean)
- [lean/ResearchConservationLadder/Action.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Action.lean)
- [lean/ResearchConservationLadder/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/AxiomReport.lean)
- [lean/ResearchConservationLadder/Central.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Central.lean)
- [lean/ResearchConservationLadder/Dual.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Dual.lean)
- [lean/ResearchConservationLadder/Native.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Native.lean)
- [lean/ResearchConservationLadder/Reachable.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Reachable.lean)

## Test source map

- [tests/test_ladder.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/tests/test_ladder.py): 14 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/README.md)
- [SEALED_PINS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/SEALED_PINS.json)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/SOURCE_MANIFEST.json)
- [TREE_CONTRACT.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/TREE_CONTRACT.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/evidence/receipt.json)
- [input.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/input.json)
- [ladder.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/ladder.py)
- [lean/ResearchConservationLadder.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder.lean)
- [lean/ResearchConservationLadder/Action.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Action.lean)
- [lean/ResearchConservationLadder/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/AxiomReport.lean)
- [lean/ResearchConservationLadder/Central.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Central.lean)
- [lean/ResearchConservationLadder/Dual.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Dual.lean)
- [lean/ResearchConservationLadder/Native.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Native.lean)
- [lean/ResearchConservationLadder/Reachable.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/ResearchConservationLadder/Reachable.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/lean/lean-toolchain)
- [pytest.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/pytest.ini)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/run.py)
- [tests/test_ladder.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/tests/test_ladder.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/conservation_ladder/verify.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
