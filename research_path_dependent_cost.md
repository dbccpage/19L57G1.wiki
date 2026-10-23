# Research reference: path_dependent_cost

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 8 / 3 |
| Test files / statically named test definitions | 2 / 29 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/path_dependent_cost/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/STATUS.md):

> The preceding rung proved that a cost of the form `P(apply s d) − P s`
> telescopes: fixed by the endpoints, blind to the route, and zero around every
> closed walk. It therefore cannot witness a nonzero route discrepancy or
> circulation. This is not a classification of every obstruction. The rung
> named what was missing — a cost that is additive along composition, reads
> the state, and is **not** of that form — and did not have one.
>
> Here is one, and it has a reading rather than a construction:
>
> > **`rule_span`.** A uniform rule is a commitment over *all* pluggings of
> > its form. What that commitment ranges over is not a property of the rule.
> > It is a property of the state the rule is made in. So price the rule by
> > what it ranges over **at the moment it is made**: commit before the state
> > grows and the commitment is narrow, commit after and the same commitment
> > reaches further.
>
> Two routes, same start, same finish:

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_path_dependent.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/run_path_dependent.py) | Write the deterministic receipt for the path_dependent_cost run. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', and every theorem named in 'AxiomReport.lean' reported.  A manual receipt: no CI gate runs this file.  Exit 0 on success, 1 with a named failure otherwise. AuthorityEffect: None. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/verify_pins.py) | Verify SOURCE_MANIFEST.json against the snapshot this tree was derived against, and report what has moved since. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/CLAIM_LEDGER.md): Claim ledger — path_dependent_cost
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/PREDICTIONS.md): Predictions, frozen before anything ran; Chronology, stated against myself; Predicted
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/PROMPT.md): path_dependent_cost — the native run charter; The question; Write root and seal; What must be settled, in order; Refusals
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/STATUS.md): path_dependent_cost: the price of a commitment is when you make it; Frozen inputs; Declared readings; Terminals, each with its scope; The full candidate table

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [costs.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/costs.py) | The candidate costs, each declared with the reading that motivates it. Names: profile_size, reach, context_opening, item_count, redundancy, empty_admission, arity_debt, width_at_admission, rule_span, mention_deficit, reads_the_base |
| [exactness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/exactness.py) | Deciding exactness, twice, by two methods that must agree. Names: Verdict, edge_weights, potentials, circulations, decide, nonself_cycle_witness, commuting_squares, square_witness |
| [movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/movegraph.py) | The estate's move graph, and its cycle structure. Names: item_kind, Edge, Cycle, MoveGraph, build, boundary_moves |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/PathDependentCost.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/PathDependentCost.lean)
- [lean/PathDependentCost/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/PathDependentCost/AxiomReport.lean)
- [lean/PathDependentCost/Cochain.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/PathDependentCost/Cochain.lean)

## Test source map

- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/test_forbidden.py): 10 statically named test definitions.
- [test_path_dependent.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/test_path_dependent.py): 19 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/STATUS.md)
- [costs.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/costs.py)
- [exactness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/exactness.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/.gitignore)
- [lean/PathDependentCost.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/PathDependentCost.lean)
- [lean/PathDependentCost/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/PathDependentCost/AxiomReport.lean)
- [lean/PathDependentCost/Cochain.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/PathDependentCost/Cochain.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/lean/lean-toolchain)
- [movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/movegraph.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/pyproject.toml)
- [receipts/path_dependent_cost.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/receipts/path_dependent_cost.json)
- [run_path_dependent.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/run_path_dependent.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/test_forbidden.py)
- [test_path_dependent.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/test_path_dependent.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/path_dependent_cost/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
