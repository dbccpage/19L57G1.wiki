# Research reference: reach_additivity

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 7 / 3 |
| Test files / statically named test definitions | 2 / 27 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/reach_additivity/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/STATUS.md):

> The preceding rung left as its second open whether a base-relative cost is
> additive along composition, on the stated ground that additivity would give
> the estate a price for a sequence of moves rather than a re-measurement.
>
> It is additive. It is additive for a whole class of costs and not just the
> one that was asked about, and the reason it is additive is the reason it is
> useless for the thing the question was reaching toward.
>
> > A cost of the form `P(apply(base, delta)) − P(base)` **telescopes**. Its
> > total along a sequence of moves is the functional's value at the end minus
> > its value at the start, so it cannot tell one route from another, and its
> > total around any closed walk is **zero**. It therefore cannot witness a
> > nonzero route discrepancy or circulation. This rung does not define or
> > classify every possible obstruction.
>
> And the counterweight, which is what actually settles the question: **the
> sealed item count is additive along composition too.** So additivity does
> not distinguish a base-relative cost from a base-free one, and was never the
> property worth asking for.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_additivity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/run_additivity.py) | Write the deterministic receipt for the reach_additivity run. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', and every theorem named in 'AxiomReport.lean' reported.  A manual receipt: no CI gate runs this file.  Exit 0 on success, 1 with a named failure otherwise. AuthorityEffect: None. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/verify_pins.py) | Verify SOURCE_MANIFEST.json against the snapshot this tree was derived against, and report what has moved since. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/CLAIM_LEDGER.md): Claim ledger — reach_additivity
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/PREDICTIONS.md): Predictions, frozen before anything ran; Chronology, stated against myself; Predicted
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/PROMPT.md): reach_additivity — the native run charter; The question; Write root and seal; The two operations, declared; What must be settled, in order
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/STATUS.md): reach_additivity: additivity holds, and it buys the opposite of what was wanted; Frozen inputs; Declared readings; Terminals, each with its scope; The prediction record

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [additivity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/additivity.py) | Composition of responses, and what a difference cost does along it. Names: profile_size, form_count, datum_count, compose, act, diff_cost, SequentialCheck, sequential_check, additivity_check, item_kind, self_loops, constructed_self_loops, path_end, path_total_diff, path_total_items |
| [survey.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/survey.py) | The rectangle, and every check run over it. Names: rectangle, sequential_survey, additivity_survey, self_loop_survey, circulation_witness |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ReachAdditivity.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/ReachAdditivity.lean)
- [lean/ReachAdditivity/Additive.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/ReachAdditivity/Additive.lean)
- [lean/ReachAdditivity/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/ReachAdditivity/AxiomReport.lean)

## Test source map

- [test_additivity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/test_additivity.py): 17 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/test_forbidden.py): 10 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/STATUS.md)
- [additivity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/additivity.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/.gitignore)
- [lean/ReachAdditivity.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/ReachAdditivity.lean)
- [lean/ReachAdditivity/Additive.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/ReachAdditivity/Additive.lean)
- [lean/ReachAdditivity/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/ReachAdditivity/AxiomReport.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/pyproject.toml)
- [receipts/reach_additivity.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/receipts/reach_additivity.json)
- [run_additivity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/run_additivity.py)
- [survey.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/survey.py)
- [test_additivity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/test_additivity.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/test_forbidden.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reach_additivity/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
