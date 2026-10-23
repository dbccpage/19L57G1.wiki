# Research reference: described_replay

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 45 |
| Python / Lean source files | 13 / 8 |
| Test files / statically named test definitions | 3 / 80 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/described_replay/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/STATUS.md):

> [METATHEORY] The source snapshot is
> `f4b1dcd3d3edc9e4d1557ad71ab8bf199cf762be`; its tree is
> `c992aa1f6270399439f02319e436d2d789776f92`.
>
> [DECLARED_POLICY] The only write root is `research/described_replay/`.
> The sealed paths, shared files, root tests and configuration, the prose census
> pin, and every sibling research tree remained read-only.
>
> [METATHEORY] Commit
> `950b0a75982c8a0c80c33a74d98f9d2a7eba1457` froze `PROMPT.md`,
> `PREDICTIONS.md`, and the first source-object/span manifest and verifier
> versions before the first enumeration. The native prompt SHA-256 is
> `26181bc26863a085f423606020e8a4576ee32b06b1ea14a3c93f5afe0df16eb7`;
> the sole predictions freeze SHA-256 is
> `3c78da7af6d25296d34020eb5e6579070ad4e8dc529ef415b375a19f6bd1f204`.
>
> [METATHEORY] The supplied outside-bet commitment was omitted from the first
> manifest version and added during the completion audit as
> `outside_bet_commitment_sha256`; `verify_pins.py` was amended at the same time
> to enforce that exact field. This post-computation custody repair changes no
> prediction, declared class, source object, source span, or result.
>
> [METATHEORY] The first `.gitattributes` order allowed generic JSON handling to
> override the exact-byte receipt and manifest rules. The completion audit moved
> the two `-text` rules after the generic rule and added explicit LF handling for
> the local Python, Markdown, TOML, Lean, and toolchain text families. Attribute
> and byte checks below record this transport repair; it changes no payload.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_described_replay.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/run_described_replay.py) | Render or check every deterministic Python receipt for this rung. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/verify_lean.py) | Build and audit the rung-local Lean package and its frozen receipts. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/verify_pins.py) | Verify source custody, native freezes, and the write boundary. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/CLAIM_LEDGER.md): Described replay claim ledger; Storage note (2026-09-18)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/PREDICTIONS.md): Predictions and declarations frozen before computation; First freeze: shared finite class; First freeze: description and decoder; First freeze: one-event stepper; First freeze: class-wide reproduction
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/PROMPT.md): Described replay: native construction charter; Boundary; Pinned native supply; Seed clause one; Seed clause two
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/STATUS.md): Described replay status; Boundary and chronology; Declared readings; Five-stage register; Computed values

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [class_replay.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/class_replay.py) | Model-layer replay and the complete in-class candidate matrix. Names: ModelReplay, CandidateCell, class_members, model_replay, execute_class_process, feed_candidate, candidate_cell, complete_candidate_matrix, successful_candidate_indices, render_description_stage, render_stepper_stage, render_class_replay |
| [cost_ledger.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/cost_ledger.py) | Finite checking and finding ledger over a reconstructed response space. Names: NewDatum, NewForm, NewInst, NewRuleAll, FinderResult, ResponseEventRun, separation_base, slot_tuples, contexts, plug, derivable, profile, separable, satisfies, item_key, canonical_delta, delta_key, mu1, mu2, delta_events, execute_response_events, execute_delta, apply_delta, response_valid, has_removable_rule, has_irrelevant_new_datum, has_irrelevant_new_form, instances_miss_target, iter_cost1_items, iter_pruned_cost2, iter_full_deltas, candidates_at_cost, checking_cost, find_responses, item_json, delta_json, supplied_response_json, canonical_regime_key, grouped_winners, render_cost_ledger |
| [description.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/description.py) | Local finite event kernel and descriptions for ''DR-C-2-1-3''. Names: AdmissionError, Regime, Supply, AdmitDatum, AdmitForm, AdmitInst, AdmitRuleAll, Impose, step, replay, certify, Process, event_to_symbol, EventSymbolValid, EventSymbolInvalid, decode_event_symbol, event_from_symbol, is_class_member, process_key, enumerate_members, enumerate_description_regimes, encode_token, DescriptionTokenValid, DescriptionTokenInvalid, decode_token, Description, DecodeValid, DecodeInvalid, encode_history, encode_description, encode, decode_description_tagged, validate_description, prepare_description, decode_description, decoder_domain, description_is_admission_only, description_price, event_json, event_from_json, regime_json, deterministic_json_bytes, event_sha256, regime_sha256, process_json, process_sha256, description_json, prepared_decode_is_valid, description_sha256 |
| [diagonal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/diagonal.py) | Self-description and bounded terminal reporting for the frozen class. Names: ReporterCell, target_reaches_terminal, candidate_report, outside_report_cost, candidate_run_cost, outside_report, description_as_class_process, self_description_witness_indices, reporter_cell, complete_reporter_matrix, successful_reporter_indices, empty_member, one_datum_member, diagonal_member, diagonal_disagrees, render_diagonal_stage |
| [receipt_io.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipt_io.py) | Names: DuplicateNameError, strict_json_loads, load_json_object, deterministic_json_bytes, deterministic_gzip_bytes, strict_gzip_payload, write_bytes_atomic, write_gzip_atomic, write_json_atomic |
| [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/register.py) | Five-stage terminal register and priced leftovers. Names: render_register, render_tau |
| [stepper.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/stepper.py) | One-event described-state transition for ''DR-C-2-1-3''. Names: DescribedState, PreparedState, Step, Done, Invalid, initial_state, initial_state_from_preparation, step_described, consume_prepared_events, iterate_stepper, terminal_result, stepper_total |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/DescribedReplay.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay.lean)
- [lean/DescribedReplay/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/AxiomReport.lean)
- [lean/DescribedReplay/Core.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Core.lean)
- [lean/DescribedReplay/Description.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Description.lean)
- [lean/DescribedReplay/Provenance.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Provenance.lean)
- [lean/DescribedReplay/Reporting.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Reporting.lean)
- [lean/DescribedReplay/Reproduction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Reproduction.lean)
- [lean/DescribedReplay/Stepper.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Stepper.lean)

## Test source map

- [test_described_replay.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/test_described_replay.py): 44 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/test_forbidden.py): 25 statically named test definitions.
- [test_verifiers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/test_verifiers.py): 11 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/STATUS.md)
- [class_replay.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/class_replay.py)
- [cost_ledger.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/cost_ledger.py)
- [description.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/description.py)
- [diagonal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/diagonal.py)
- [lean/DescribedReplay.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay.lean)
- [lean/DescribedReplay/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/AxiomReport.lean)
- [lean/DescribedReplay/Core.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Core.lean)
- [lean/DescribedReplay/Description.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Description.lean)
- [lean/DescribedReplay/Provenance.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Provenance.lean)
- [lean/DescribedReplay/Reporting.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Reporting.lean)
- [lean/DescribedReplay/Reproduction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Reproduction.lean)
- [lean/DescribedReplay/Stepper.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/DescribedReplay/Stepper.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/pyproject.toml)
- [receipt_io.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipt_io.py)
- [receipts/lean/axioms.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/lean/axioms.json)
- [receipts/lean/injections.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/lean/injections.json)
- [receipts/lean/machine_receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/lean/machine_receipt.json)
- [receipts/pins/injections.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/pins/injections.json)
- [receipts/python/class_replay.json.gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/class_replay.json.gz)
- [receipts/python/cost_ledger.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/cost_ledger.json)
- [receipts/python/description.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/description.json)
- [receipts/python/diagonal.json.gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/diagonal.json.gz)
- [receipts/python/injections.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/injections.json)
- [receipts/python/machine_receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/machine_receipt.json)
- [receipts/python/register.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/register.json)
- [receipts/python/stepper.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/stepper.json)
- [receipts/python/tau.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/receipts/python/tau.json)
- [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/register.py)
- [run_described_replay.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/run_described_replay.py)
- [stepper.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/stepper.py)
- [test_described_replay.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/test_described_replay.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/test_forbidden.py)
- [test_verifiers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/test_verifiers.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/described_replay/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
