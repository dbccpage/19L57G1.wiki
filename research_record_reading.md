# Research reference: record_reading

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 28 |
| Python / Lean source files | 13 / 4 |
| Test files / statically named test definitions | 6 / 84 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/record_reading/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
> Not registered in `.github/workflows/verify.yml`: its checks run locally
> through `verify.py` (section 5).
>
> **Result.**  The represented execution family's machine retains a tape and
> named its next obstacle: no enablement reads it.  Here one does.  A recorded
> setting's enablement `hctrl p x k` — operation `k` may fire at datum `x`
> when the datum before it on the record is `p` — is represented in the same
> device, one binary form per operation, by the instance
> `(3 + nops + k, [p, x])`; the program is a well-formed regime
> (`encodeR_wf`); the interpreter is the merged one with one change, that it
> reads the record before the edge (`renabled`, `previous`), and the record
> it reads is what the last firing wrote (`previous_fire`) — no host log.
> Simulation and reflection hold against the reference step stated on the
> setting (`rsuccessors_sound`, `rsuccessors_complete`); the runner never
> selects (`rrun_branch`) and only appends (`robs_prefix`); the memoryless
> class embeds (`lift_RStep`, `lift_renabled`).  **The distinction is real
> and disappears with the record**: on the observed family's setting the
> program `twist` visits `0, 1, 0, 0` from datum 0 — at its third step it is
> where it started and leaves another way (`record_is_read`) — which no run
> of the merged machine does (`memoryless_functional`), and forgetting the
> record collapses the run to `[0, 1]` (`forget_twist`).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/run.py) | Write and check this family's record: ''evidence/record.json''. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/verify_sources.py) | Read-only custody checks for the sealed and merged inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/CLAIMS.md): Claims: the record read, and a class of laws selected against; The record read (W02); CL-RR-01 — the record-reading program is a well-formed regime; CL-RR-02 — the record enablement is read faithfully, as a relation; CL-RR-03 — the record is what the process wrote, and nothing else
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/README.md): Record reading: an enablement that reads the retained record, and a class of laws selected against; 1. The record read ('lean/Record.lean'); 2. The selection ('lean/Select.lean'); 2a. A record read two entries deep ('lean/Depth.lean'); The ceiling of a depth-two read, and the ladder

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/depth.py) | A record read two entries deep, and the ladder of reading depths. Names: Recorded2, ctrl_form, forms_of, r2step, events_r2, encode_r2, r2program, r2program_by_replay, r2enabled, r2enabled_at, before, depth_reader, r2step_det, r2next, r2iter, r2obs, r2init, r2trace, lift2, windows, functional, keys, deterministic_choices, realized_tapes, ladder |
| [record.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/record.py) | The record read: an enablement that reads the retained record. Names: Recorded, nops, ctrl_form, rstep, events_r, encode_r, rprogram, rprogram_by_replay, present, renabled, renabled_at, previous, synced, rsuccessors, record_reader, rstep_det, rrun_det, rrun, rinit, rtrace, rnext, riter, robs, lift, forget, twist, turncoat, check_base |
| [selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/selection.py) | A class of laws and a discriminating input. Names: SelectError, memoryless_class, record_class, reader_of, state_of, observe, survivors, at_pair, next_value, signature, signatures, readout_of, reached_pairs, partition, burden, minimum_burden, fired_at, annotated_run, annotated_signature, annotated_partition, second_readout, residual_reason, enablements, contains, experiment |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Depth.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Depth.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Inventory.lean)
- [lean/Record.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Record.lean)
- [lean/Select.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Select.lean)

## Test source map

- [tests/test_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_depth.py): 22 statically named test definitions.
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_evidence.py): 9 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_lean_gate.py): 4 statically named test definitions.
- [tests/test_record.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_record.py): 17 statically named test definitions.
- [tests/test_selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_selection.py): 20 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_sources.py): 12 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/SOURCE_MANIFEST.json)
- [depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/depth.py)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/evidence/lean.json)
- [evidence/record.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/evidence/record.json)
- [lean/Depth.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Depth.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Inventory.lean)
- [lean/Record.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Record.lean)
- [lean/Select.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/Select.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/pyproject.toml)
- [record.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/record.py)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/run.py)
- [selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/selection.py)
- [tests/test_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_depth.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_evidence.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_lean_gate.py)
- [tests/test_record.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_record.py)
- [tests/test_selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_selection.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/tests/test_sources.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/record_reading/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
