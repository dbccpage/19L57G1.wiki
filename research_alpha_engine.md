# Research reference: alpha_engine

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 45 |
| Python / Lean source files | 30 / 2 |
| Test files / statically named test definitions | 17 / 169 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/alpha_engine/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/README.md):

> Outside the sealed derivation.  Consumes sealed `code/derivation` **by
> import** (the six runtime modules named in `SOURCE_MANIFEST.json`).  It
> does not copy those modules, does not claim proved equivalence to them,
> and does not amend `prompt/`, `paper/`, `code/`, `lean4/Derivation/`, or
> `artifacts/`.
>
> This tree is a **local receipt**.  It is **not** gate 11: it is not
> listed in `.github/workflows/verify.yml`, and `research/README.md` is
> outside this write root.
>
> Proposal, evaluation, and authorization are distinct.
>
> - A `Proposal` is Supply-shaped: recording it changes no admitted state.
> - `evaluate` enumerates sealed `min_responses`, quotients with ephemeral
>   children, and retains every iso class.  It never admits.  A score is
>   not a license.  Grades `Tie` / `UniqueClass` / `UniqueDelta` / `None`
>   are not returned and are not licenses.
> - A `License` names a granter, a scope, and authorized `CanonKey`s.  It
>   is not an `Event`.  There is no revoke API and no integer class
>   selector.  A License of a sole class is still an apply.
>   *2026-09-25:* a `License` also records the declaration it authorizes
>   (source history digest, target, measure, bounds) and applies only
>   there; Driver A checks the parent's replay, recomputes the evaluation
>   from the sealed kernel and executes the recomputed member, never the
>   caller's.  See the closeout audit in `STATUS.md`.

## Freeze precedence

The September 28 author-approved freeze in [Genesis closeout](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/GENESIS_CLOSEOUT.md) governs the bound trees. Preserved 'FREEZE CANDIDATE' or 'not frozen' headers do not undo that later record. This Wiki edits none of those bytes. See [Second derivation](second_derivation_and_freeze).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/check_coverage.py) | Independent 95% statement and branch gate over this tree's Python. |
| [inject_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/inject_boundary.py) | Live injections for the closeout audit's admission-boundary repairs. |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/run.py) | Proposal-evaluation-authorization record runner. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/verify.py) | Every local check of this tree, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/verify_lean.py) | Compile the local harness proofs and compare reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/verify_sources.py) | Read-only custody checks for the sealed derivation blobs this tree imports. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/CLAIM_LEDGER.md): Claims: proposal-evaluation-authorization harness over sealed minima; AE-PEA-FOLD; AE-EVAL-INERT; AE-TIE-RETENTION; AE-LICENSE-NOT-EVENT
- [PAPER1_ALIGNMENT_AUDIT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/PAPER1_ALIGNMENT_AUDIT.md): Audit Report: Paper 1 Narrative Alignment Against Alpha Engine PEA Local Receipts; 1. Executive Summary & Claim Discipline Posture; 1.1 Purpose and Posture; 1.2 Claim Hygiene Rule Compliance; 1.3 Core Audit Findings Across the Five Axes
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/README.md): research/alpha_engine; Proposal, evaluation, authorization; Running
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/STATUS.md): alpha_engine: conservative standing of this land; 2026-09-25: closeout audit of the admission boundary; What holds, scoped; OPEN; Receipt comparisons

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [driver_a.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/driver_a.py) | Driver A: explore licensed retained classes by sealed replay. Names: UnlicensedExploreError, ExploreResult, representative_delta, bound_evaluation, check_evidence, apply_licensed, explore, three_phase_record, refuse_auto_apply |
| [evaluate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/evaluate.py) | Evaluation: sealed minima, ephemeral quotient, declared base untouched. Names: evaluate, fresh_retained_keys, persist_eval_events_on_base, declared_base_mutated |
| [handoff_demo.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/handoff_demo.py) | Alpha handoff: four demonstrations on the sealed Challenge-3 fixtures. Names: compute, record_bytes, main |
| [harness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/harness.py) | Frozen harness types for the proposal-evaluation-authorization fold. Names: HarnessError, LicenseSelectorError, LicenseIsNotEventError, PresentAsAdmitError, SeventhEventError, GradeIsNotLicenseError, UniqueDeltaAutoApplyError, EvaluationPersistedEventError, LeftoverIsNotDemandError, NodeIntegrityError, LicenseBindingError, SubstitutedMemberError, ForgedEvaluationError, Proposal, RetainedClass, EvalResult, License, Node, jsonable, present, as_admit, as_event, history_digest, check_node_integrity, check_license_binding, make_license, key_by_index, license_from_grade, apply_unique_delta, leftover_as_demand, append_sealed_event |
| [proposer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/proposer.py) | Proposer hole: other research procedures may offer Deltas only. Names: SelectorOccupancyError, OfferingError, Proposer, occupy |
| [search_policy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/search_policy.py) | Declared SearchPolicy: a subset of retained iso-class keys. Names: FabricatedClassError, CensusError, PolicyCensus, SearchPolicy, record_census, declared_explore_first, declared_bounded_priority, declared_constraint_pruned, declared_cost_budgeted |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Harness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/Harness.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/Inventory.lean)

## Test source map

- [tests/test_admission_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_admission_boundary.py): 26 statically named test definitions.
- [tests/test_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_coverage.py): 12 statically named test definitions.
- [tests/test_denied_license.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_denied_license.py): 5 statically named test definitions.
- [tests/test_driver_a.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_driver_a.py): 4 statically named test definitions.
- [tests/test_evaluation_events.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_evaluation_events.py): 7 statically named test definitions.
- [tests/test_fabricated_class.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_fabricated_class.py): 6 statically named test definitions.
- [tests/test_grade_stamp.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_grade_stamp.py): 5 statically named test definitions.
- [tests/test_handoff.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_handoff.py): 10 statically named test definitions.
- [tests/test_harness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_harness.py): 10 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_lean_gate.py): 6 statically named test definitions.
- [tests/test_no_auto_apply.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_no_auto_apply.py): 3 statically named test definitions.
- [tests/test_policy_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_policy_census.py): 6 statically named test definitions.
- [tests/test_proposer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_proposer.py): 8 statically named test definitions.
- [tests/test_receipt.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_receipt.py): 6 statically named test definitions.
- [tests/test_search_policy_extensions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_search_policy_extensions.py): 41 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_sources.py): 11 statically named test definitions.
- [tests/test_vocabulary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_vocabulary.py): 3 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/CLAIM_LEDGER.md)
- [PAPER1_ALIGNMENT_AUDIT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/PAPER1_ALIGNMENT_AUDIT.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/check_coverage.py)
- [driver_a.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/driver_a.py)
- [evaluate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/evaluate.py)
- [evidence/handoff_demo.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/evidence/handoff_demo.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/evidence/lean.json)
- [evidence/three_phase.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/evidence/three_phase.json)
- [handoff_demo.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/handoff_demo.py)
- [harness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/harness.py)
- [inject_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/inject_boundary.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/.gitignore)
- [lean/Harness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/Harness.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/lean/lean-toolchain)
- [proposer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/proposer.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/run.py)
- [search_policy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/search_policy.py)
- [tests/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/__init__.py)
- [tests/test_admission_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_admission_boundary.py)
- [tests/test_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_coverage.py)
- [tests/test_denied_license.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_denied_license.py)
- [tests/test_driver_a.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_driver_a.py)
- [tests/test_evaluation_events.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_evaluation_events.py)
- [tests/test_fabricated_class.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_fabricated_class.py)
- [tests/test_grade_stamp.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_grade_stamp.py)
- [tests/test_handoff.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_handoff.py)
- [tests/test_harness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_harness.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_lean_gate.py)
- [tests/test_no_auto_apply.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_no_auto_apply.py)
- [tests/test_policy_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_policy_census.py)
- [tests/test_proposer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_proposer.py)
- [tests/test_receipt.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_receipt.py)
- [tests/test_search_policy_extensions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_search_policy_extensions.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_sources.py)
- [tests/test_vocabulary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/tests/test_vocabulary.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/alpha_engine/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
