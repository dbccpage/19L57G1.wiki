# Research reference: two_sided_commitment

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 13 |
| Python / Lean source files | 4 / 0 |
| Test files / statically named test definitions | 1 / 22 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/two_sided_commitment/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/STATUS.md):

> `AuthorityEffect: None`.  This tree records; it does not certify.
>
> The sealed derivation takes one demand kind from outside, one demand per
> round.  The sibling `identification_dual` showed the machine can regenerate
> its own work by flipping the demand kind at a fixpoint, under a declared
> switch.  The sibling `standing_commitment` worktree, open when this rung's
> inputs were frozen, showed by finite computation that one standing
> declaration makes growth generate separation demands with no act in
> between.  This rung joins the two: a **two-sided standing commitment**,
> declared once over every pair of datum indices present or future (apart,
> same, or free), and **growth** as the only external event after the
> declaration.  Both demand kinds are read off the state; no event flips a
> demand kind, because the grammar has none.  The challenge is `PROMPT.md`;
> the predictions were frozen before the first run in `PREDICTIONS.md`;
> every result is in `receipts/two_sided_commitment.json`, which regenerates
> byte-identically, with every node and edge in
> `receipts/full/two_sided_commitment_full.json.gz`, whose uncompressed
> content regenerates identically and whose sha256 the summary records.
>
> - `PROMPT.md` sha256
>   `d96cab6efc4c89ee99dda4e7f911325e5e14b4b554444943834e0e1e914a028d`
> - `PREDICTIONS.md` sha256
>   `b9dea8cea62749321422da6b1ba01f76dc1af16624d9e8d5ea44e6338f46e333`,
>   written and hashed before the first computation, scored mechanically by
>   `run_two_sided.py`, never edited.
> - Sealed sources and the sibling `research/identification_dual/dual.py`
>   pinned as Git blobs at snapshot
>   `7fcd72f618e676a88df65efed4926ac3c11eacbe` in `SOURCE_MANIFEST.json`;
>   `verify_pins.py` checks them at HEAD and checks that the frozen texts
>   have not moved.
> - Declared bounds: the sealed grammar and measures; at most two items per
>   response; form arity at most two; fifteen rounds; a pre-expansion node
>   guard of two hundred and fifty; at most five admitted data.  Five
>   commitments, declared in `PROMPT.md` by rule on indices.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_two_sided.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/run_two_sided.py) | Write the deterministic receipts for the two-sided commitment rung. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/verify_pins.py) | Verify the sealed sources this tree imports and the frozen texts. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/CLAIM_LEDGER.md): Claim ledger: two_sided_commitment; Prediction record
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/PREDICTIONS.md): Predictions, written and hashed before the first run
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/PROMPT.md): PROMPT: one stake and a stream; 0. Isolation; 1. The stake; 2. The stream; 3. Responses
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/STATUS.md): two_sided_commitment: one stake and a stream; Frozen inputs; Quotient repair; Terminals, each with its scope; Predictions scored (mechanically, in the receipt)

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [two_sided.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/two_sided.py) | One stake and a stream: a two-sided standing commitment under growth. Names: Commitment, commitment_named, Declare, Answer, TState, ts_step, ts_replay, certify, honoured, demands, honoured_pairs, response_valid, Minima, min_responses, closure_targets, key_of, diagnostics, TNode, TEdge, TTree, genesis_history, build_ts_tree, paths, growth_epochs, pre_growth_nodes, sealed_closed_counts, event_json, node_json, edge_json, has_fresh_datum, sealed_readings, replay_regime |

## Test source map

- [test_two_sided.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/test_two_sided.py): 22 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/STATUS.md)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/pyproject.toml)
- [receipts/full/two_sided_commitment_full.json.gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/receipts/full/two_sided_commitment_full.json.gz)
- [receipts/two_sided_commitment.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/receipts/two_sided_commitment.json)
- [run_two_sided.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/run_two_sided.py)
- [test_two_sided.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/test_two_sided.py)
- [two_sided.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/two_sided.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/two_sided_commitment/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
