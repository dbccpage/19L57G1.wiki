# Research reference: reach_measure

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 8 / 3 |
| Test files / statically named test definitions | 2 / 25 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/reach_measure/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/STATUS.md):

> The sealed measures read the response and nothing else. `mu1` is the item
> count; `mu2` refines it by new-form arity sum. A single instance and a
> single uniform rule are both one item of zero new-form arity, so both cost
> `mu1 = 1` and `mu2 = (1, 0)`. An optimizer running on either cannot tell
> "adjust these two" from "abolish the distinction for everyone."
>
> This rung declares a third measure that reads the state:
>
>     REACH(base, delta) = the number of pluggings that become derivable.
>
> Nothing is weighted by hand. `mu3 = (reach, item count)`, lexicographic,
> reach leading.
>
> Native `PROMPT.md` and `PREDICTIONS.md` were frozen before either side ran.
> `PREDICTIONS.md` says so in its own chronology section: `reach.py` existed,
> neither side module did, the Lean package did not, and no value in the file
> had been computed.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_reach.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/run_reach.py) | Run both sides and write the receipt deterministically (''--out DIR''). |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', and every theorem named in 'AxiomReport.lean' reported.  A manual receipt: no CI gate runs this file.  Exit 0 on success, 1 with a named failure otherwise. AuthorityEffect: None. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/verify_pins.py) | Verify SOURCE_MANIFEST.json against the snapshot this tree was derived against, and report what has moved since. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/CLAIM_LEDGER.md): Claim ledger — reach_measure
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/PREDICTIONS.md): Predictions, frozen before either side ran; Chronology; The declared measure, frozen; Predicted
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/PROMPT.md): reach_measure — the native run charter; The question; Write root and seal; The measure, declared; Refusals
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/STATUS.md): reach_measure: a base-relative cost, and the prediction it broke; Frozen inputs, and an amendment recorded rather than hidden; Declared readings; Terminals, each with its scope; The prediction record

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [dual_side.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/dual_side.py) | The reach measure applied to the identification demands. Names: load_receipt, regime_of, bounds_of, demand_rows, report |
| [reach.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/reach.py) | The reach measure: how much observable content a response creates. Names: profile_size, reach, mu3, item_kind, delta_kind, Priced, price, measure_key, minima_under, separates_kinds |
| [sealed_side.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/sealed_side.py) | The reach measure applied to the sealed separation demand. Names: valid_responses, report, base_relative_witness, order_inversion_witness |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ReachMeasure.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/ReachMeasure.lean)
- [lean/ReachMeasure/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/ReachMeasure/AxiomReport.lean)
- [lean/ReachMeasure/Blindness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/ReachMeasure/Blindness.lean)

## Test source map

- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/test_forbidden.py): 10 statically named test definitions.
- [test_reach.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/test_reach.py): 15 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/STATUS.md)
- [dual_side.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/dual_side.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/.gitignore)
- [lean/ReachMeasure.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/ReachMeasure.lean)
- [lean/ReachMeasure/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/ReachMeasure/AxiomReport.lean)
- [lean/ReachMeasure/Blindness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/ReachMeasure/Blindness.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/pyproject.toml)
- [reach.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/reach.py)
- [receipts/reach_measure.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/receipts/reach_measure.json)
- [run_reach.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/run_reach.py)
- [sealed_side.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/sealed_side.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/test_forbidden.py)
- [test_reach.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/test_reach.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_measure/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
