# Research reference: typed_translation

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 36 |
| Python / Lean source files | 18 / 2 |
| Test files / statically named test definitions | 6 / 120 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/typed_translation/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/STATUS.md):

> This page is rendered from `receipts/typed_translation.json`; `verify_prose.py`
> recomputes it and fails on any drift.  The freeze-first commit is
> `2f576e58`.  The requirements hash is
> `4588457ed5ad0ac41868f214cc2041512f049c76d52f33200656c92783d2853a` and the predictions hash is
> `a3a8e79d32795a932d930b54f2eba984c3a04fbce68bfd758a0e51532c22dc23`.
>
> The bounded forward/backward carrier result is **MAP_WITH_PRICE**.
> The exact-cost subquestion is **PROVED_EXACT_COST_OBSTRUCTION** at the declared
> form witness.  Extension outside the frozen carriers is **OPEN_AT_BOUND**.
>
> The two independent history enumerators agree on 1459 valid
> ordered prefixes.  All 128 candidates were evaluated;
> 2 pass, both at statement price
> 2.  They differ only by the direct versus
> complemented address family, and the orientation quotient agrees.
>
> The representative's maximum forward additive distortion is
> `mu1 = 4` and `mu2 = 12`.  These are bounds
> on the frozen history space, not general theorems and not acceptance filters.
>
> The nearby shell contains 1326 non-typed states.  It has
> zero silent truncations and uses every named decoder refusal category.  The
> literal category names were fixed in the kernel build, because the freeze
> required named categories but did not enumerate their strings; that omission
> is not rewritten into the frozen text.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/check_coverage.py) | Fresh, exact-file-set, independent 95 percent line and branch gate. |
| [run_translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/run_translation.py) | Write or check the deterministic receipt and its rendered prose. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/verify_lean.py) | Clean-build and total-inventory verifier for the independent Lean package. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/verify_pins.py) | Verify freeze order, exact source blobs, vendored values, and isolation. |
| [verify_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/verify_prose.py) | Bind all published result prose byte-for-byte to a fresh computation. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/CLAIM_LEDGER.md): Typed translation: claim ledger
- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/FINDINGS.md): Typed translation: findings; Direction one — the map; Direction two — removal; Residual
- [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/MANUAL.md): Typed translation: gate injections
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/PREDICTIONS.md): Typed translation: frozen predictions; P1 — candidate population; P2 — a bounded typed map exists; P3 — the map needs two semantic capabilities; P4 — exact cost fails, with a computed price
- [REQUIREMENTS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/REQUIREMENTS.md): Typed translation: frozen requirements; 1. Classification ledger; 2. The two carriers; 2.1 Sealed-side bounded carrier; 2.2 Boundary-side typed carrier
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/STATUS.md): Typed translation: status; Terminal results; Frozen predictions; Mechanical removal; Scope

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [code/typed_translation/enumerate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/enumerate.py) | Unpruned source-history and translation-candidate censuses. Names: enumerate_histories, enumerate_histories_unpruned, canonical_history_order, unique_states, Candidate, enumerate_candidates, enumerate_candidates_product, iter_permutations |
| [code/typed_translation/model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/model.py) | Typed source and boundary carriers for the bounded translation experiment. Names: SourceEvent, SourceState, SourceReplay, SourceRefusal, source_kind, source_label, source_accepts, source_step, replay_source, RawKind, Mark, BoundaryState, RawEvent, Transaction, BoundaryReplay, BoundaryRefusal, replay_boundary, flatten_transactions, source_raw_trace, measure |
| [code/typed_translation/removal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/removal.py) | Total one-field boundary-removal experiment over the vendored row census. Names: DependenceClass, DependenceRow, load_rows, carrier_record, remove_boundary, evaluate_probe, actual_class, claimed_class, score_row, removal_report |
| [code/typed_translation/report.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/report.py) | Deterministic receipt construction, prediction scoring, and prose rendering. Names: canonical_json, sha256, score_predictions, build_receipt, render_status, render_findings, render_claim_ledger, rendered_prose |
| [code/typed_translation/translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/translation.py) | Codecs, typed histories, task comparison, and common-measure pricing. Names: address_for, labels_for_state, encode_state, DecodeResult, decode_state, typed_states, translate_history, decode_history, boundary_task, nearby_shell, shell_report, CandidateVerdict, statement_capabilities, evaluate_candidate, distortion_report, provenance_witness |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/TypedTranslation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/TypedTranslation.lean)
- [lean/TypedTranslation/Basic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/TypedTranslation/Basic.lean)

## Test source map

- [tests/test_enumeration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_enumeration.py): 14 statically named test definitions.
- [tests/test_gates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_gates.py): 10 statically named test definitions.
- [tests/test_model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_model.py): 27 statically named test definitions.
- [tests/test_removal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_removal.py): 18 statically named test definitions.
- [tests/test_report.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_report.py): 13 statically named test definitions.
- [tests/test_translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_translation.py): 38 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/CLAIM_LEDGER.md)
- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/FINDINGS.md)
- [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/MANUAL.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/PREDICTIONS.md)
- [REQUIREMENTS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/REQUIREMENTS.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/check_coverage.py)
- [code/typed_translation/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/__init__.py)
- [code/typed_translation/enumerate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/enumerate.py)
- [code/typed_translation/model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/model.py)
- [code/typed_translation/removal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/removal.py)
- [code/typed_translation/report.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/report.py)
- [code/typed_translation/translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/code/typed_translation/translation.py)
- [lean/TypedTranslation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/TypedTranslation.lean)
- [lean/TypedTranslation/Basic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/TypedTranslation/Basic.lean)
- [lean/axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/axioms.txt)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/lean/lean-toolchain)
- [pinned/boundary_dependence.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/pinned/boundary_dependence.json)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/pyproject.toml)
- [receipts/typed_translation.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/receipts/typed_translation.json)
- [run_translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/run_translation.py)
- [tests/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/__init__.py)
- [tests/test_enumeration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_enumeration.py)
- [tests/test_gates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_gates.py)
- [tests/test_model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_model.py)
- [tests/test_removal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_removal.py)
- [tests/test_report.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_report.py)
- [tests/test_translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/tests/test_translation.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/verify_pins.py)
- [verify_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/typed_translation/verify_prose.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
