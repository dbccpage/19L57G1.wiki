# Research reference: symmetry_floor

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 11 |
| Python / Lean source files | 5 / 1 |
| Test files / statically named test definitions | 1 / 23 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/symmetry_floor/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/STATUS.md):

> `AuthorityEffect: None.` Open research tree. Nothing under the seal is touched.
> The only changed path outside `research/symmetry_floor/` is the corresponding
> local-receipt row and count in `research/README.md`.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/verify_lean.py) | Compile this tree's Lean file and check every theorem's axioms against a census. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/CLAIM_LEDGER.md): Claim ledger — symmetry_floor; Theorem-level; Exhaustion; Computation; Negative
- [KERNEL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/KERNEL.md): Why equivariant deterministic rules preserve held renamings; 1. The obstruction; What the proof does not assume; 2. The obstruction is the whole story, not a side condition; Counted, not argued
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/STATUS.md): STATUS — symmetry_floor; Terminals; How to run it; Cost; Not registered with the gate

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/carrier.py) | The glyph carrier, its renamings, and what each inscription holds still. Names: relabel, reflect, apply, held, ways, name_of, render, parse, data_count, divider_count, size, with_shape, generation, objects, still_everywhere |
| [floor.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/floor.py) | The floor for single-valued rules that agree with declared renamings. Names: closed_carrier, agrees_with_renamings, holds_the_floor, rule_carrying, containment_matches_constructibility, predicted_rule_count, counted_rule_count, BreakPrice, price_of_a_break, report |
| [thread.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/thread.py) | A branching growth relation and its distance from the invariant thread. Names: step, step_agrees_with_renamings, thread_at, distance, thread_is_unique, distance_never_falls, held_can_return, population, holds_by_distance, object_count, object_count_closed_form, pasts, single_past_count, report |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/SymmetryFloor.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/lean/SymmetryFloor.lean)

## Test source map

- [test_symmetry_floor.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/test_symmetry_floor.py): 23 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/CLAIM_LEDGER.md)
- [KERNEL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/KERNEL.md)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/STATUS.md)
- [carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/carrier.py)
- [floor.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/floor.py)
- [lean/SymmetryFloor.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/lean/SymmetryFloor.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/pyproject.toml)
- [test_symmetry_floor.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/test_symmetry_floor.py)
- [thread.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/thread.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/symmetry_floor/verify_lean.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
