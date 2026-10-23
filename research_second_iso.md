# Research reference: second_iso

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 33 |
| Python / Lean source files | 10 / 10 |
| Test files / statically named test definitions | 5 / 148 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/second_iso/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/STATUS.md):

> `AuthorityEffect: None`.  Counts in this file are dated 2026-09-24.  A
> receipt is not a proof; a pin proves only that a source did not move; a
> gate is proved by the defect it fails on, and every injection this rung
> ran is recorded in `research/second/MANUAL.md` with its observed failure.
>
> Rung three's leftover X-3, quoted verbatim in `CLAIM_LEDGER.md` from a
> pinned span: the index up to the implemented isomorphism.  Rung three's
> own application of the seed's next-rung rule, pinned as a second span,
> selects it, because it extends the census of challenge five -- a second
> reading of the row for succession, bearing on the row for symmetry -- and
> because no leftover reduces the count of declared inputs.
>
> `research/second/PLAN.md` item five assigns "run forward" and the census
> to rungs four and five.  As in rung three, this rung follows the seed's
> rule, which the plan's item six defers to, and not the list; the plan is
> not edited.
>
> RECONSTRUCTION, with a pin note per file, as `PROMPT.md` declared before
> any Lean was built.  Four reconstruction modules reproduce seven pinned
> sources verbatim: the sealed kernel slice (`Kernel.lean`, from `Basic.lean`
> and `Inertia.lean`), the sealed isomorphism structure and the transport of
> collapse across it (`IsoKernel.lean`, from `Minimality.lean` and the parked
> `IsoCollapse.lean`), the track-one sibling's stake and demand slice
> (`Inherited.lean`), and rung three's prefix reading and first count
> (`IndexSlice.lean`).  `test_reconstruction.py` compares them declaration by
> declaration with the pinned blobs AT THE SNAPSHOT: 73 shared declarations,
> all identical after comments, namespace and `open` lines are stripped and
> whitespace is normalized; the omitted declarations are pinned by name.

## Freeze precedence

The September 28 author-approved freeze in [Genesis closeout](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/GENESIS_CLOSEOUT.md) governs the bound trees. Preserved 'FREEZE CANDIDATE' or 'not frozen' headers do not undo that later record. This Wiki edits none of those bytes. See [Second derivation](second_derivation_and_freeze).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/check_coverage.py) | The dual ninety-five percent coverage gate, measured from inside this rung. |
| [run_iso_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/run_iso_index.py) | Run the rung-four cross-check and write the receipt. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/verify_lean.py) | Build this rung's self-contained Lean package and audit it. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/verify_pins.py) | Verify the sources this rung consumes and the frozen texts it froze. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/CLAIM_LEDGER.md): CLAIM LEDGER: rung four -- the first-demand index up to the implemented isomorphism; The leftover this rung takes, quoted by pin; Stage one: the reconstructions; Stage two: a demand transported across the isomorphism; Stage three: countermodels for the stakes that are not uniform
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/PREDICTIONS.md): PREDICTIONS: rung four -- the first-demand index up to the implemented isomorphism; Declared before the compile: the FW-DEF census this rung commits to; Stage one -- transport of a demand across the isomorphism; Stage two -- the countermodels for the three stakes that are not uniform; Stage three -- presentation tokens
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/PROMPT.md): PROMPT: rung four -- the first-demand index up to the implemented isomorphism; Where the question comes from; The objects; The question; What is reconstructed and what is native
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/STATUS.md): STATUS: rung four -- the first-demand index up to the implemented isomorphism; The question, and where it came from; Source policy, declared before the first compile; What is proved, what is computed, what is open; The frozen predictions, scored

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [iso_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/iso_index.py) | The finite cross-check for rung four: the first-demand index up to the implemented isomorphism. Names: Keys, partition, partition_disagreements, brute_automorphism_count, automorphism_report, carries_from_profiles, statuses_from_profiles, orbit, Population, regime_order, build_population, first_reaching, class_split_report, trajectories, index_table, varying_classes, trajectory_report, renamed_token, rename_history, token_report, exhibited_histories, prefix_regimes, stake_named, exhibited_report, all_reports |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/SecondIso.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso.lean)
- [lean/SecondIso/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/AxiomReport.lean)
- [lean/SecondIso/Check.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Check.lean)
- [lean/SecondIso/Countermodel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Countermodel.lean)
- [lean/SecondIso/IndexSlice.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/IndexSlice.lean)
- [lean/SecondIso/Inherited.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Inherited.lean)
- [lean/SecondIso/IsoKernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/IsoKernel.lean)
- [lean/SecondIso/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Kernel.lean)
- [lean/SecondIso/Trajectory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Trajectory.lean)
- [lean/SecondIso/Transport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Transport.lean)

## Test source map

- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_census.py): 30 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_forbidden.py): 21 statically named test definitions.
- [test_iso_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_iso_index.py): 46 statically named test definitions.
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_pins.py): 45 statically named test definitions.
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_reconstruction.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/CLAIM_LEDGER.md)
- [FWDEF_CENSUS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/FWDEF_CENSUS.json)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/check_coverage.py)
- [iso_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/iso_index.py)
- [lean/SecondIso.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso.lean)
- [lean/SecondIso/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/AxiomReport.lean)
- [lean/SecondIso/Check.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Check.lean)
- [lean/SecondIso/Countermodel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Countermodel.lean)
- [lean/SecondIso/IndexSlice.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/IndexSlice.lean)
- [lean/SecondIso/Inherited.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Inherited.lean)
- [lean/SecondIso/IsoKernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/IsoKernel.lean)
- [lean/SecondIso/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Kernel.lean)
- [lean/SecondIso/Trajectory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Trajectory.lean)
- [lean/SecondIso/Transport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/SecondIso/Transport.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/pyproject.toml)
- [receipts/iso_index.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/receipts/iso_index.json)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/receipts/lean_axioms.txt)
- [run_iso_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/run_iso_index.py)
- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_census.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_forbidden.py)
- [test_iso_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_iso_index.py)
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_pins.py)
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/test_reconstruction.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_iso/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
