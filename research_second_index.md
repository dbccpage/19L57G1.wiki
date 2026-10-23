# Research reference: second_index

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 29 |
| Python / Lean source files | 10 / 6 |
| Test files / statically named test definitions | 5 / 138 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/second_index/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/STATUS.md):

> `AuthorityEffect: None`.  Counts in this file are dated 2026-09-23.  A
> receipt is not a proof; a pin proves only that a source did not move; a
> gate is proved by the defect it fails on, and every injection this rung
> ran is recorded in `research/second/MANUAL.md` with its observed failure.
>
> The sibling rung's leftover L-2, quoted verbatim in `CLAIM_LEDGER.md`
> from a pinned span: the first-demand index over an arbitrary run.  The
> seed's next-rung rule selects it, because it extends the census of
> challenge five at the row for succession and because the parallel track
> recorded the count of declared inputs at two with no reduction proved.
>
> **Deviation from the plan's execution list, recorded.**  Item four of
> `research/second/PLAN.md`, pinned here as a span, assigns the engine of
> the seed's challenge three to this ordinal.  The seed's next-rung rule --
> which the plan's own item six defers to -- selects L-2.  This rung
> follows the rule and NOT the list; the engine is undone, is named as
> leftover X-5 below, and nothing of it is started here.  `PLAN.md` is not
> edited: a plan committed before substantive work is not rewritten to
> match what happened.

## Freeze precedence

The September 28 author-approved freeze in [Genesis closeout](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/GENESIS_CLOSEOUT.md) governs the bound trees. Preserved 'FREEZE CANDIDATE' or 'not frozen' headers do not undo that later record. This Wiki edits none of those bytes. See [Second derivation](second_derivation_and_freeze).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/check_coverage.py) | The dual ninety-five percent coverage gate, measured from inside this rung. |
| [run_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/run_index.py) | Run the rung-three cross-check and write the receipt. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/verify_lean.py) | Build this rung's self-contained Lean package and audit it. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/verify_pins.py) | Verify the sources this rung consumes and the frozen texts it froze. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/CLAIM_LEDGER.md): CLAIM LEDGER: rung three -- the first-demand index over an arbitrary run; The leftover this rung takes, quoted by pin; Stage one: the reconstructions; Stage two: the index; Stage three: existence, and the decision it needs
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/PREDICTIONS.md): PREDICTIONS: rung three -- the first-demand index over an arbitrary run; Declared before the compile: the FW-DEF census this rung commits to; Stage one -- the prefix reading; Stage two -- the index over an arbitrary run; Stage three -- the countermodels
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/PROMPT.md): PROMPT: rung three -- the first-demand index over an arbitrary run; Where the question comes from; The question; The decision problem the question raises, named before it is met; What is reconstructed and what is native
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/STATUS.md): STATUS: rung three -- the first-demand index over an arbitrary run; The question, and where it came from; Source policy, declared before the first compile; What is proved, what is computed, what is open; The frozen predictions, scored

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/index.py) | The finite cross-check for rung three: the first-demand index. Names: base_genesis, base_regime, Observations, first_index_forward, first_index_scan, event_descriptor, history_descriptor, regime_shape, Rectangle, build_rectangle, replay_check, StakeReport, stake_report, crosscheck, cessation_kinds_over, base_report, all_reports, grammar_refuses |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/SecondIndex.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex.lean)
- [lean/SecondIndex/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/AxiomReport.lean)
- [lean/SecondIndex/Countermodel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Countermodel.lean)
- [lean/SecondIndex/Index.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Index.lean)
- [lean/SecondIndex/Inherited.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Inherited.lean)
- [lean/SecondIndex/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Kernel.lean)

## Test source map

- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_census.py): 23 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_forbidden.py): 21 statically named test definitions.
- [test_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_index.py): 43 statically named test definitions.
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_pins.py): 45 statically named test definitions.
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_reconstruction.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/CLAIM_LEDGER.md)
- [FWDEF_CENSUS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/FWDEF_CENSUS.json)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/check_coverage.py)
- [index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/index.py)
- [lean/SecondIndex.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex.lean)
- [lean/SecondIndex/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/AxiomReport.lean)
- [lean/SecondIndex/Countermodel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Countermodel.lean)
- [lean/SecondIndex/Index.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Index.lean)
- [lean/SecondIndex/Inherited.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Inherited.lean)
- [lean/SecondIndex/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/SecondIndex/Kernel.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/pyproject.toml)
- [receipts/index.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/receipts/index.json)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/receipts/lean_axioms.txt)
- [run_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/run_index.py)
- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_census.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_forbidden.py)
- [test_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_index.py)
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_pins.py)
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/test_reconstruction.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_index/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
