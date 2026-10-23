# Research reference: estate_honesty

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 11 |
| Python / Lean source files | 4 / 0 |
| Test files / statically named test definitions | 1 / 13 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/estate_honesty/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/STATUS.md):

> - **Gate 11 Status**: Registered 2026-09-25 (see the dated note below).
> - **Receipts**: The test suite runs in the workflow's research job.
> - **Verification**: Verified via local Python test suite (`test_estate_honesty.py`).
> - **Census scope**: The frozen `ESTATE_AUDIT_REPORT.md` and `audit_summary.json` cover the 48 trees present at audit time. The `audit_estate.py` script dynamically discovers trees from `research/README.md` on each run, so future runs will reflect the current tree count.
>
> - **The snapshot is historical.** `audit_summary.json` and `ESTATE_AUDIT_REPORT.md`
>   are the 2026-09-10 audit: 48 trees, 523 root tests collected over 41 files
>   against a root `README.md` row of 481, and 1530 kernel axiom reports. They do
>   not describe the estate today, and `test_estate_honesty.py` tests them only
>   as that record (`test_dated_snapshot_20260910`).
> - **Live counts are no longer compared with frozen literals.** Four tests did
>   that: 56 trees, 43 local receipts, 523 collected / 41 files / README 481, and
>   1530 reports / 75 modules. At `827bf983` the first three failed (103 trees,
>   90 local receipts, 598 collected) with nothing wrong in the estate. The live
>   path is now tested for parser health (root collection succeeds, its per-file
>   counts equal an independent nodeid read, the tree census equals the generated
>   table in `research/README.md`, the gate-11 reading differs from that table's
>   column only on `second`, report counts are non-zero) and for drift
>   arithmetic (drift = current - README), whatever the populations are.
> - **No silent fallback.** `audit_estate.py` used to substitute 41 files / 481
>   collected when it could not parse the Tests row of the root `README.md`; it
>   now raises.
> - **Withdrawn.** Section 3.1 of `ESTATE_AUDIT_REPORT.md` says the root
>   `README.md` is "under blind seal". It is not: the seal contract in `CLAUDE.md`
>   names `prompt/`, `paper/`, `code/`, `lean4/Derivation/` and `artifacts/`. The
>   report is left as written because it is the dated record; the generator no
>   longer says it.
> - `audit_estate.py --write` overwrites the dated record, and
>   `test_dated_snapshot_20260910` then fails by design.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/verify_sources.py) | Source verification for research/estate_honesty. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/CLAIMS.md): estate_honesty: claims; CL-ESTATE-HONESTY
- [ESTATE_AUDIT_REPORT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/ESTATE_AUDIT_REPORT.md): Research Estate Honesty Audit Report; 1. Executive Summary & Epistemic Boundaries; 2. Gate 11 CI Integration vs. Local Receipts Census; 3. Test Count Drift Reconciliation; 3.1 Root Pytest Suite Reconciliation
- [RECONCILED_CLAIMS_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/RECONCILED_CLAIMS_LEDGER.md): Reconciled Estate Claims Ledger; 1. Purpose & Claim Discipline; 2. Epistemic Attestation Standard
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/STATUS.md): estate_honesty: status; 2026-09-18: the audit numbers are a dated record; 2026-09-25: the workflow counts follow the workflow; registered

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [audit_estate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/audit_estate.py) | audit_estate.py — Comprehensive Research Estate Honesty Auditor. Names: TreeAuditRecord, parse_readme_trees, check_verify_yml, audit_trees, parse_pytest_collect_output, audit_test_counts, audit_axioms, generate_audit_report, generate_claims_ledger, main |
| [axiom_inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/axiom_inventory.py) | axiom_inventory.py — Research Estate Axiom Inventory and Gate Inspector. Names: inspect_tree_axiom_scripts, main |

## Test source map

- [test_estate_honesty.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/test_estate_honesty.py): 13 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/CLAIMS.md)
- [ESTATE_AUDIT_REPORT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/ESTATE_AUDIT_REPORT.md)
- [RECONCILED_CLAIMS_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/RECONCILED_CLAIMS_LEDGER.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/STATUS.md)
- [audit_estate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/audit_estate.py)
- [audit_summary.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/audit_summary.json)
- [axiom_inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/axiom_inventory.py)
- [research_axioms.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/research_axioms.json)
- [test_estate_honesty.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/test_estate_honesty.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/estate_honesty/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
