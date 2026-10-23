# Research reference: setting_translation

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 9 / 5 |
| Test files / statically named test definitions | 4 / 52 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/setting_translation/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
> Not registered in `.github/workflows/verify.yml`: its checks run locally
> through `verify.py` (section 7).
>
> **Result.** A finite setting of the primitive-difference signature — a
> carrier `{0, …, n-1}`, decidable difference, retention and protection
> stores, two designated endpoints and finitely many admitted operations — is
> a regime of the sealed grammar, with no new primitive: every store is a
> binary judgment form whose instances are the pairs it asserts, and every
> admitted operation is a binary judgment form whose instances are its graph.
> The encoding is well-formed and faithful instance by instance, and all nine
> candidate readings of the setting (`W`, `A`, `Bs`, `Bc`, `Bl`, `C`, `D`,
> `E`, `F`) are decided on it beside the designated pair, which the regime
> does not carry.  Reading `E` — no admitted composite identifies the
> endpoints — is exactly "no chain of operation-form instances runs the
> endpoints together", and a chain longer than `n * n` revisits a pair of
> positions, so the criterion is decidable.  This closes the item PR #149
> listed under *Not claimed*: "a translation of a setting's operations,
> retention or protection into the sealed grammar".

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/run.py) | Replay the census without changing its source inputs. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/verify_sources.py) | Read-only custody checks for the sealed inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/CLAIMS.md): Claims: a setting as a regime of the sealed grammar; CL-ST-01 — every finite setting is a well-formed regime; CL-ST-02 — the encoding is faithful instance by instance; CL-ST-03 — eight readings decide on the encoding beside the pair; CL-ST-04 — irreducibility is the chain criterion, and it is decidable
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/README.md): Setting translation: a primitive-difference setting as a regime of the sealed grammar; 1. The translation ('lean/Translation.lean'); 2. Operations as forms, and reading E ('lean/Chains.lean'); 3. When a difference is internal ('lean/Visible.lean'); 4. The engine at an encoded pair

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/translation.py) | A finite setting as a regime of the sealed grammar: the translation, its faithfulness census over the sealed universe of settings, and the sealed engine restarted from encoded settings. Names: TranslationError, FiniteSetting, events, encode, expected_instances, faithful, visible_rows_columns, visible, run, words, no_chain, no_chain_reach, readings, from_sealed, to_sealed, rows_of, verdict_sources, reading_of, restart, universe_census, sealed_settings_census, two_point_census, census |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Chains.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Chains.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Inventory.lean)
- [lean/Transcription.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Transcription.lean)
- [lean/Translation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Translation.lean)
- [lean/Visible.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Visible.lean)

## Test source map

- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_evidence.py): 6 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_lean_gate.py): 4 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_sources.py): 12 statically named test definitions.
- [tests/test_translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_translation.py): 30 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/SOURCE_MANIFEST.json)
- [evidence/census.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/evidence/census.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/evidence/lean.json)
- [lean/Chains.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Chains.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Inventory.lean)
- [lean/Transcription.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Transcription.lean)
- [lean/Translation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Translation.lean)
- [lean/Visible.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/Visible.lean)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/run.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_evidence.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_lean_gate.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_sources.py)
- [tests/test_translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/tests/test_translation.py)
- [translation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/translation.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/setting_translation/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
