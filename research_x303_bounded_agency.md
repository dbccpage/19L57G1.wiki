# Research reference: x303_bounded_agency

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 29 |
| Python / Lean source files | 19 / 2 |
| Test files / statically named test definitions | 3 / 30 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/x303_bounded_agency/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/README.md):

> Local research tree. Not enumerated by gate 11. Receipts are produced by
> `python research/x303_bounded_agency/verify.py --check`.
>
> Python lives in split modules under 1k lines. `agency.py` is a re-export.
> Lean `BoundedAgency.lean` is a Nat-indexed toy; it does not transport the
> Python controller.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/verify.py) | Verification and governance harness for Target X303: Bounded Operational Agency. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/verify_sources.py) | Source verification for research/x303_bounded_agency. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/CLAIMS.md): Claims: Target X303; What it supports; What it does not support; Narrowest defensible claim
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/README.md): Target X303: Bounded Operational Agency

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [_bootstrap.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/_bootstrap.py) | Shared import bootstrap for this research tree. AuthorityEffect: None. |
| [actions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/actions.py) | Candidate actions and factories. AuthorityEffect: None. Names: CandidateAction, add_instance_action, remove_instance_action, toggle_rule_action, add_requirement_action |
| [agency.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/agency.py) | Target X303: Bounded Operational Agency. Thin re-export. |
| [controller.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/controller.py) | Bounded agent controller. AuthorityEffect: None. Names: AgentStepResult, AgentController |
| [envelope.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/envelope.py) | Viability envelope and stable-subsystem boundary. AuthorityEffect: None. Names: StableSubsystem, ViabilityEnvelope |
| [evaluation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/evaluation.py) | Counterfactual evaluation of candidate actions. AuthorityEffect: None. Names: UtilityVector, ActionEvaluation, CausalEvaluator |
| [keys.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/keys.py) | Canonical digests and isomorphism keys. AuthorityEffect: None. Names: canonical_model_digest, compute_canon_key |
| [licensing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/licensing.py) | Authorization license and licensed apply. AuthorityEffect: None. Names: AbilitySet, ActionProposal, License, ActionAuthorizer, LicensedDriver |
| [memory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/memory.py) | Finite FIFO memory horizon. AuthorityEffect: None. Names: MemoryRecord, BoundedMemory |
| [receipts.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/receipts.py) | Deterministic agency-step receipts. AuthorityEffect: None. Names: AgencyReceipt |
| [refusal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/refusal.py) | Typed refusal reasons. AuthorityEffect: None. Names: RefusalReason, UnlicensedActionError |
| [selector.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/selector.py) | Exact rational multicriteria selection. AuthorityEffect: None. Names: MulticriteriaSelector |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/BoundedAgency.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/lean/BoundedAgency.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/lean/Inventory.lean)

## Test source map

- [tests/test_causal_evaluation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/tests/test_causal_evaluation.py): 9 statically named test definitions.
- [tests/test_licensing_firewall.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/tests/test_licensing_firewall.py): 9 statically named test definitions.
- [tests/test_viability_envelope.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/tests/test_viability_envelope.py): 12 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/SOURCE_MANIFEST.json)
- [__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/__init__.py)
- [_bootstrap.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/_bootstrap.py)
- [actions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/actions.py)
- [agency.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/agency.py)
- [controller.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/controller.py)
- [envelope.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/envelope.py)
- [evaluation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/evaluation.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/evidence/receipt.json)
- [keys.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/keys.py)
- [lean/BoundedAgency.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/lean/BoundedAgency.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/lean/lean-toolchain)
- [licensing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/licensing.py)
- [memory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/memory.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/pyproject.toml)
- [receipts.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/receipts.py)
- [refusal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/refusal.py)
- [selector.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/selector.py)
- [tests/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/tests/__init__.py)
- [tests/test_causal_evaluation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/tests/test_causal_evaluation.py)
- [tests/test_licensing_firewall.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/tests/test_licensing_firewall.py)
- [tests/test_viability_envelope.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/tests/test_viability_envelope.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x303_bounded_agency/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
