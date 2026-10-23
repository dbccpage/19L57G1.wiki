# Research reference: thinghood

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 10 |
| Python / Lean source files | 4 / 0 |
| Test files / statically named test definitions | 1 / 15 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/thinghood/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/STATUS.md):

> A packet that supplies an agent prompt for one construction run.  It
> does not itself answer the questions.  It records the boundary under
> which an agent may begin building.
>
> This tree is an explicitly non-sealed research surface.  It must not
> modify or regenerate anything under `prompt/`, `paper/`, `code/`,
> `lean4/Derivation/`, or `artifacts/`.
>
> It follows the precedent of the sibling trees
> `research/primitive_difference_tower/`, `research/portable_interface/`,
> `research/blind_restart/`, `research/partial_decide/`, and
> `research/genesis_continuation/`.  Vocabulary is taken from
> `research/genesis_continuation/native_terms.md` plus the native names
> already fixed in `lean4/Derivation/PrimDiff.lean` and
> `lean4/Derivation/PrimitivePassage.lean`.  The prompt introduces the
> caller-supplied word **thing** as an externally imposed challenge, not
> as a derived object.
>
> Nothing external is named here.
>
> - `PROMPT.md` -- the whole of what a solver is given.  Demands,
>   refusals, and a reply format.  No winning candidate is tabulated.
> - `STATUS.md` -- this boundary note and the result of the run below
> - `CLAIM_LEDGER.md` -- stable claims, evidence classes, and falsifiers
> - `thing.py` -- the finite candidate grammar, cost, predicates, and reports
> - `test_thing.py` -- positive and adversarial negative tests
> - `run_thing.py` -- deterministic receipt writer
> - `receipts/thing.json` -- the regenerated, timestamp-free receipt

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_thing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/run_thing.py) | Write the deterministic thinghood receipt. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/verify_sources.py) | Source verification for research/thinghood. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/CLAIM_LEDGER.md): Thinghood claim ledger
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/PROMPT.md): 19L57G1 research run -- thinghood and the unforced dynamical law; 0. Why this run exists; 1. Repository boundary; 2. Evidence classes; 3. The two questions
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/STATUS.md): Thinghood research packet -- status; Repository boundary; What is here; Registration note; How to run

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [thing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/thing.py) | Finite, local reference model for the thinghood construction run. Names: Bill, Candidate, CollapseWitness, all_candidates, law_holds, all_functions, pushforward, collapsing_functions, collapse_witness, collapse_fails_law, is_datum, is_difference, is_thing, candidate_tags, candidate_isomorphic, canonical_key, minimality_report, class_results, implication_lattice, law_order_report, tick_analysis, dynamics_report, adversarial_attacks, prompt_hash, build_receipt |

## Test source map

- [test_thing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/test_thing.py): 15 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/CLAIM_LEDGER.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/STATUS.md)
- [receipts/thing.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/receipts/thing.json)
- [run_thing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/run_thing.py)
- [test_thing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/test_thing.py)
- [thing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/thing.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/thinghood/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
