# Research reference: second_class

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 32 |
| Python / Lean source files | 10 / 9 |
| Test files / statically named test definitions | 5 / 147 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/second_class/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/STATUS.md):

> `AuthorityEffect: None`.  Counts in this file are dated 2026-09-25.  A
> receipt is not a proof; a pin proves only that a source did not move; a
> gate is proved by the defect it fails on, and every injection this rung
> ran is recorded in `research/second/MANUAL.md` with its observed failure.
>
> Rung five's leftover Z-1, quoted verbatim in `CLAIM_LEDGER.md` from a
> pinned span: the element count across the isomorphism.  Rung seven's own
> application of the seed's next-rung rule, pinned as a second span,
> selects it, because it extends the census of challenge five -- the row
> for recurrence, and irreversibility up to the isomorphism -- it is the
> smaller of the two eligible leftovers, and no leftover reduces the count
> of declared inputs.
>
> `research/second/PLAN.md` item five assigns "run forward" and the census
> to rungs four and five.  As in rungs three to seven, this rung follows the
> seed's rule, which the plan's item six defers to, and not the list; the
> plan is not edited.
>
> RECONSTRUCTION, with a pin note per file, as rungs three to seven did.
> Two reconstruction modules reproduce three pinned sealed sources
> verbatim: the sealed kernel slice (`Kernel.lean`, from `Basic.lean` and
> `Inertia.lean`) and the sealed isomorphism structure (`IsoKernel.lean`,
> from `Minimality.lean` lines 169-224).  `test_reconstruction.py` compares
> them declaration by declaration with the pinned blobs AT THE SNAPSHOT: 41
> shared declarations, all identical after comments and namespace lines
> are stripped and whitespace is normalized; the omitted declarations are
> pinned by name.

## Freeze precedence

The September 28 author-approved freeze in [Genesis closeout](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/GENESIS_CLOSEOUT.md) governs the bound trees. Preserved 'FREEZE CANDIDATE' or 'not frozen' headers do not undo that later record. This Wiki edits none of those bytes. See [Second derivation](second_derivation_and_freeze).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/check_coverage.py) | The dual ninety-five percent coverage gate, measured from inside this rung. |
| [run_class.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/run_class.py) | Run the rung-eight cross-check and write the receipt. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/verify_lean.py) | Build this rung's self-contained Lean package and audit it. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/verify_pins.py) | Verify the sources this rung consumes and the frozen texts it froze. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/CLAIM_LEDGER.md): CLAIM LEDGER: rung eight -- the element count across the isomorphism; The leftover this rung takes, quoted by pin; Stage one: the reconstruction; Stage two: the counts across the isomorphism, in Lean; Stage three: the finite cross-check
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/PREDICTIONS.md): PREDICTIONS: rung eight -- the element count across the isomorphism; Declared before the compile: the FW-DEF census this rung commits to; Stage one -- the counts across the isomorphism, in Lean; Stage two -- the finite cross-check; Stage three -- the census rows and the input count
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/PROMPT.md): PROMPT: rung eight -- the element count across the isomorphism; Where the question comes from; The objects; The question; What is reconstructed and what is native
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/STATUS.md): STATUS: rung eight -- the element count across the isomorphism; The question, and where it came from; Source policy, declared before the first compile; What is proved, what is computed, what is open; Superseded, dated 2026-09-25, and left standing

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [class_count.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/class_count.py) | The finite cross-check for rung eight: the element count across the isomorphism. Names: components, counts, prefix_regimes, Recurrence, recurrences, has_unchanging_event, recurrence_report, class_report, lean_witnesses, python_reading_witness, across_bases_histories, all_reports |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/SecondClass.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass.lean)
- [lean/SecondClass/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/AxiomReport.lean)
- [lean/SecondClass/Clean.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Clean.lean)
- [lean/SecondClass/Count.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Count.lean)
- [lean/SecondClass/Counter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Counter.lean)
- [lean/SecondClass/IsoKernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/IsoKernel.lean)
- [lean/SecondClass/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Kernel.lean)
- [lean/SecondClass/Recur.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Recur.lean)
- [lean/SecondClass/Rounds.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Rounds.lean)

## Test source map

- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_census.py): 35 statically named test definitions.
- [test_class.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_class.py): 38 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_forbidden.py): 21 statically named test definitions.
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_pins.py): 47 statically named test definitions.
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_reconstruction.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/CLAIM_LEDGER.md)
- [FWDEF_CENSUS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/FWDEF_CENSUS.json)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/check_coverage.py)
- [class_count.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/class_count.py)
- [lean/SecondClass.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass.lean)
- [lean/SecondClass/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/AxiomReport.lean)
- [lean/SecondClass/Clean.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Clean.lean)
- [lean/SecondClass/Count.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Count.lean)
- [lean/SecondClass/Counter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Counter.lean)
- [lean/SecondClass/IsoKernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/IsoKernel.lean)
- [lean/SecondClass/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Kernel.lean)
- [lean/SecondClass/Recur.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Recur.lean)
- [lean/SecondClass/Rounds.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/SecondClass/Rounds.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/pyproject.toml)
- [receipts/class_count.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/receipts/class_count.json)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/receipts/lean_axioms.txt)
- [run_class.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/run_class.py)
- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_census.py)
- [test_class.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_class.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_forbidden.py)
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_pins.py)
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/test_reconstruction.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_class/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
