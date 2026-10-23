# Research reference: x310_vertical_integration

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 16 / 2 |
| Test files / statically named test definitions | 5 / 30 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/x310_vertical_integration/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/README.md):

> Local research tree. Not enumerated by gate 11. Receipts are produced by
> `python research/x310_vertical_integration/verify.py --check`.
>
> `pipeline.py` is a thin orchestrator. Stages 1, 2, 3, and 6 share the
> encoded carrier. Stages 4 and 5 are sibling solver/TMS demos under the
> same receipt. Lean `VerticalIntegration.lean` is a Nat-field toy.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/verify.py) | Verification and governance harness for Target X310: Vertical Integration Chain. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/verify_sources.py) | Source verification for research/x310_vertical_integration. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/CLAIMS.md): Claims: Target X310; What it supports; What it does not support; Narrowest defensible claim; Proof obligations before a native bridge claim
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/README.md): Target X310: Vertical Integration Harness

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [_bootstrap.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/_bootstrap.py) | Shared import bootstrap for this research tree. AuthorityEffect: None. |
| [codec.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/codec.py) | Partial substrate <-> relational embedding. AuthorityEffect: None. Names: encode_substrate_to_relational, decode_relational_to_substrate |
| [commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/commutation.py) | Commutation and determinism audits. AuthorityEffect: None. Names: audit_readout_step_commutation, audit_codec_roundtrip_commutation, DescentSquare, build_sheaf_descent_square, audit_sheaf_descent_commutation, audit_refusal_state_preservation, CommutationResidual, audit_pipeline_run_determinism, audit_commutation_residuals, run_commutation_audit |
| [pipeline.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/pipeline.py) | Target X310: six-stage research harness. AuthorityEffect: None. Names: run_vertical_pipeline |
| [receipts.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/receipts.py) | Canonical JSON and grand-receipt digests. AuthorityEffect: None. Names: canonical_json_dumps, canonical_grand_receipt_digest |
| [stages.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/stages.py) | Stage executors. AuthorityEffect: None. Names: execute_stage_1_substrate, project_model_to_locus, execute_stage_2_measurement, execute_stage_3_grounding, execute_stage_4_solver, execute_stage_5_reasoning, execute_stage_6_agency |
| [types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/types.py) | Pipeline configuration and stage result types. AuthorityEffect: None. Names: PipelineConfig, Stage1Result, Stage2Result, Stage3Result, Stage4Result, Stage5Result, Stage6Result, PipelineResult |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/lean/Inventory.lean)
- [lean/VerticalIntegration.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/lean/VerticalIntegration.lean)

## Test source map

- [tests/test_end_to_end_lifecycle.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_end_to_end_lifecycle.py): 6 statically named test definitions.
- [tests/test_pipeline_stages.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_pipeline_stages.py): 7 statically named test definitions.
- [tests/test_receipt_determinism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_receipt_determinism.py): 7 statically named test definitions.
- [tests/test_verifier_cli.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_verifier_cli.py): 2 statically named test definitions.
- [tests/test_vertical_commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_vertical_commutation.py): 8 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/SOURCE_MANIFEST.json)
- [__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/__init__.py)
- [_bootstrap.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/_bootstrap.py)
- [codec.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/codec.py)
- [commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/commutation.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/evidence/receipt.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/lean/Inventory.lean)
- [lean/VerticalIntegration.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/lean/VerticalIntegration.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/lean/lean-toolchain)
- [pipeline.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/pipeline.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/pyproject.toml)
- [receipts.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/receipts.py)
- [stages.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/stages.py)
- [tests/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/__init__.py)
- [tests/test_end_to_end_lifecycle.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_end_to_end_lifecycle.py)
- [tests/test_pipeline_stages.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_pipeline_stages.py)
- [tests/test_receipt_determinism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_receipt_determinism.py)
- [tests/test_verifier_cli.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_verifier_cli.py)
- [tests/test_vertical_commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/tests/test_vertical_commutation.py)
- [types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/types.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x310_vertical_integration/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
