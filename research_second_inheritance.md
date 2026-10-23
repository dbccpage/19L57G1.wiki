# Research reference: second_inheritance

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 12 |
| Python / Lean source files | 4 / 0 |
| Test files / statically named test definitions | 1 / 15 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/second_inheritance/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/STATUS.md):

> `AuthorityEffect: None`.  This rung records; it does not certify.
>
> Challenge zero of `research/second/SEED.md`.  Before the second
> derivation asks anything, it replays what it inherits, censuses the
> declared inputs it starts from, and shows that the inheritance alone
> does nothing.  The question is `PROMPT.md`; the predictions were frozen
> before the first run in `PREDICTIONS.md`; every result is in
> `receipts/inheritance.json`, which regenerates byte-identically.  After
> the ordered merge of the two commitment trees, this rung was repaired to
> replay them without rewriting its historical snapshot or frozen predictions.
>
> - Seed `research/second/SEED.md` sha256
>   `52439e5f75d1c599ce52dc716beb88f1dd7bfc83856ee73ce85f3a7eeec5e70e`.
> - `PROMPT.md` sha256
>   `aa804ee3eaab8b358ff347036fce8810f41f431fd68390c18d709775fd5a1447`.
> - `PREDICTIONS.md` sha256
>   `86767fe4d8b2ed73ec516855d6d78d3310c22ca6815c835ea4b46060c026ab3a`,
>   written and hashed before the first computation, scored mechanically
>   by `run_inheritance.py`, never edited.
> - Sources pinned as Git blobs at snapshot
>   `7dabce4e8f8b22c3841511b1414d879dff3d7a65` in `SOURCE_MANIFEST.json`:
>   the sealed kernel and runner, the sibling dual's engine and runner, the
>   three committed artifacts replayed here, and the sibling's committed
>   summary.  `verify_pins.py` checks them at HEAD, checks the frozen texts,
>   and checks the absent-at-snapshot record at the snapshot, not at HEAD.
> - The later commitment replay is separately pinned at exact merged base
>   `dd2aba24aca2bcfba065a8af1ff4a928b24a7907`: both commitment engines and
>   runners, the standing summary, and the two-sided summary and full export.
>   `verify_pins.py` checks each blob both at that base and at HEAD.
> - Declared bounds: the sealed grammar (two items, arity two); at most
>   five admitted data and at most eight supplies for the inertia
>   computation; the sealed closed baselines rebuilt under their own
>   parameters (fifteen rounds, guard of twelve hundred, measure mu1).

## Freeze precedence

The September 28 author-approved freeze in [Genesis closeout](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/GENESIS_CLOSEOUT.md) governs the bound trees. Preserved 'FREEZE CANDIDATE' or 'not frozen' headers do not undo that later record. This Wiki edits none of those bytes. See [Second derivation](second_derivation_and_freeze).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_inheritance.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/run_inheritance.py) | Write the deterministic receipt for rung zero. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/verify_pins.py) | Verify the sealed sources this tree imports and the frozen texts. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/CLAIM_LEDGER.md): Claim ledger: second_inheritance (rung zero); Prediction record
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/PREDICTIONS.md): Predictions, written and hashed before the first run
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/PROMPT.md): PROMPT: rung zero, replay the inheritance; The question; What is replayed; The census of declared inputs; Inertia at the second level
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/STATUS.md): second_inheritance: rung zero, replay the inheritance; Frozen inputs; Declared readings; Terminals, each with its scope; Predictions scored (mechanically, in the receipt)

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [inheritance.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/inheritance.py) | Rung zero of the second derivation: replay the inheritance. Names: replay_challenges, replay_closed, replay_dual_summary, replay_standing_summary, replay_two_sided_receipts, absent_trees, grammar_census, remaining_inputs, supplies_are_inert, all_free_growth, snapshot_commit, landed_replay_commit |

## Test source map

- [test_inheritance.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/test_inheritance.py): 15 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/STATUS.md)
- [inheritance.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/inheritance.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/pyproject.toml)
- [receipts/inheritance.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/receipts/inheritance.json)
- [run_inheritance.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/run_inheritance.py)
- [test_inheritance.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/test_inheritance.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_inheritance/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
