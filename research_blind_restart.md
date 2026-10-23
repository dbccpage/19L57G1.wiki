# Research reference: blind_restart

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 8 |
| Python / Lean source files | 4 / 0 |
| Test files / statically named test definitions | 1 / 25 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/blind_restart/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/STATUS.md):

> A packet asking whether a fresh solver, given the demands and none of the
> answers, reaches what this repository already derived — and making the
> comparison mechanical rather than impressionistic.
>
> This tree is an explicitly non-sealed research surface. It must not
> modify or regenerate anything under `prompt/`, `paper/`, `code/`,
> `lean4/Derivation/`, or `artifacts/`. It reads two artifacts and writes
> nothing outside this directory.
>
> It follows the precedent of the sibling trees
> `research/primitive_difference_tower/`, `research/portable_interface/`,
> and `research/genesis_continuation/`, and takes its vocabulary from the
> last of those: `research/genesis_continuation/native_terms.md` lists
> every native term in dependency order with its source classification.
> The kernel introduces no term that file does not already fix.
>
> Nothing external is named here. The sibling export surface states the
> rule this tree also follows: it names only objects this repository
> constructs, in this repository's own vocabulary, and the direction of the
> bridge is what makes it a bridge rather than a merge.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/verify_pins.py) | Verify the blind-restart kernel and its scoring key. |

## Reports, assumptions, claims, and operating notes

- [KERNEL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/KERNEL.md): Blind restart kernel; What is presented; Vocabulary; Firewall rules; Reply format
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/STATUS.md): Blind restart kernel — status; Repository boundary; What is here; The leak gate; Nonclaims

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [score_packet.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/score_packet.py) | Score a submitted packet against the key derived from the artifacts. Names: load_packet, score, main |
| [scoring_key.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/scoring_key.py) | Expected values for the blind-restart stages, read from the sealed artifacts. Names: Field, Stage, artifact_names, load_artifact, resolve, expected |

## Test source map

- [test_blind_restart.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/test_blind_restart.py): 25 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [KERNEL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/KERNEL.md)
- [SOURCE_PINS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/SOURCE_PINS.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/STATUS.md)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/pyproject.toml)
- [score_packet.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/score_packet.py)
- [scoring_key.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/scoring_key.py)
- [test_blind_restart.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/test_blind_restart.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/blind_restart/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
