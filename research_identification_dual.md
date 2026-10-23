# Research reference: identification_dual

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 13 |
| Python / Lean source files | 4 / 0 |
| Test files / statically named test definitions | 1 / 27 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/identification_dual/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/STATUS.md):

> `AuthorityEffect: None`.  This tree records; it does not certify.
>
> The sealed derivation answers one demand, Separate(i, j), from a genesis
> where every admitted datum is observationally collapsed.  This tree runs
> the same machine under the other demand, RequireSame(i, j), from the
> states the sealed machine ends in: the all-pairs-separated fixpoints of
> its closed-system baselines.  Nothing under the seal is modified, no
> starting state is constructed by hand, and the sealed pruning lemmas are
> not used, because they were proved for the separation demand only.  The
> challenge is `PROMPT.md`; the predictions were frozen before the first
> run in `PREDICTIONS.md`; every result is in
> `receipts/identification_dual.json`, which regenerates byte-identically,
> with every node, edge, and single-pair probe in
> `receipts/full/identification_dual_full.json.gz`, whose uncompressed
> content regenerates identically and whose sha256 the summary records.
>
> - `PROMPT.md` sha256
>   `a194961da50e2422bfe93a8ec907ddb2c791a022369e309df5f1dcdd12318d02`
> - `PREDICTIONS.md` sha256
>   `b5e066fca1cc262dfbef84db142a647c36d055bd887c0bf2f48084d180424e97`,
>   written and hashed before the first computation, scored mechanically
>   by `run_dual.py`, never edited.
> - Sealed sources pinned as Git blobs at snapshot
>   `f4b1dcd3d3edc9e4d1557ad71ab8bf199cf762be` in `SOURCE_MANIFEST.json`;
>   `verify_pins.py` checks them at HEAD and checks that the frozen texts
>   have not moved.
> - Declared bounds, unchanged from the seal: at most two items per
>   response, form arity at most two, fifteen rounds, a pre-expansion node
>   guard of two hundred and fifty.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/run_dual.py) | Write the deterministic receipt for the identification dual. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/verify_pins.py) | Verify the sealed sources this tree imports and the frozen texts. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/CLAIM_LEDGER.md): Claim ledger: identification_dual; Prediction record
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/PREDICTIONS.md): Predictions, written and hashed before the first run
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/PROMPT.md): PROMPT: the identification demand on the sealed fixpoints; 0. Isolation; 1. Genesis; 2. The demand; 3. Readings of persistence (both carried)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/STATUS.md): identification_dual: the sealed machine run under the other demand; Frozen inputs; Terminals, each with its scope; Predictions scored (mechanically, in the receipt); What this tree does not claim

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/dual.py) | The sealed machine run under the other demand. Names: RequireSame, Retract, Switch, State, dual_step, dual_replay, certify, separated_pairs, class_count, demanded_pairs, wanted_stores, response_valid, Minima, min_responses, state_key, automorphisms, pair_orbits, closure_targets, item_kinds, diagnostics, Genesis, sealed_fixpoints, DNode, DEdge, DTree, genesis_history, build_dual_tree, paths, branch_report, pair_probe, reversal_probe, event_json, regime_json, delta_json, node_json, edge_json, admitted_fresh_data, events_json, is_admit_datum |

## Test source map

- [test_dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/test_dual.py): 27 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/STATUS.md)
- [dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/dual.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/pyproject.toml)
- [receipts/full/identification_dual_full.json.gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/receipts/full/identification_dual_full.json.gz)
- [receipts/identification_dual.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/receipts/identification_dual.json)
- [run_dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/run_dual.py)
- [test_dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/test_dual.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/identification_dual/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
