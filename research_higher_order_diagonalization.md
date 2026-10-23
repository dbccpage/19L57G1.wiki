# Research reference: higher_order_diagonalization

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 22 |
| Python / Lean source files | 11 / 4 |
| Test files / statically named test definitions | 4 / 19 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/verify_lean.py) | Verify Lean 4 formalization receipts for research/higher_order_diagonalization. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/verify_sources.py) | Verify this tree's source manifest against the repository. |

## Reports, assumptions, claims, and operating notes

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/FINDINGS.md): FINDINGS: Higher-Order Observer Separation Capacity and Diagonalization; VERDICT; THE SEPARATION SPECTRUM; THE HIGHER-ORDER DIAGONAL BOUND; WHAT WOULD HAVE CHANGED OUR MIND

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [python/diagonalization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/diagonalization.py) | Higher-order diagonalization theorem and adversarial pair generation. Names: find_collision, higher_order_diagonalization, diagonal_evaluation_fibers, verify_duality |
| [python/observer_hierarchy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/observer_hierarchy.py) | Finite observer hierarchy and canonical isomorphism coarsening. Names: flip_token, flip_seq, le_seq, canon_seq, ScaleRegime, is_isomorphic, prefix_k, Observer, eval_observer, observer_equiv, compose_higher_order |
| [python/separation_capacity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/separation_capacity.py) | Separation capacity bounds and scale depth gap. Names: nat_to_bits, bits_to_nat, capacity, canonical_family_size, canonical_test_regime, capacity_gap, enumerate_canonical_regimes |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Diagonalization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/Diagonalization.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/Inventory.lean)
- [lean/ObserverHierarchy.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/ObserverHierarchy.lean)
- [lean/SeparationCapacity.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/SeparationCapacity.lean)

## Test source map

- [python/tests/test_diagonalization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_diagonalization.py): 5 statically named test definitions.
- [python/tests/test_observer_hierarchy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_observer_hierarchy.py): 7 statically named test definitions.
- [python/tests/test_separation_capacity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_separation_capacity.py): 5 statically named test definitions.
- [python/tests/test_verify_lean_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_verify_lean_reports.py): 2 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/FINDINGS.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/SOURCE_MANIFEST.json)
- [lean/Diagonalization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/Diagonalization.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/Inventory.lean)
- [lean/ObserverHierarchy.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/ObserverHierarchy.lean)
- [lean/SeparationCapacity.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/SeparationCapacity.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/lean/lean-toolchain)
- [python/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/__init__.py)
- [python/diagonalization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/diagonalization.py)
- [python/observer_hierarchy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/observer_hierarchy.py)
- [python/separation_capacity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/separation_capacity.py)
- [python/tests/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/__init__.py)
- [python/tests/test_diagonalization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_diagonalization.py)
- [python/tests/test_observer_hierarchy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_observer_hierarchy.py)
- [python/tests/test_separation_capacity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_separation_capacity.py)
- [python/tests/test_verify_lean_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/python/tests/test_verify_lean_reports.py)
- [receipts/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/receipts/lean.json)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/receipts/lean_axioms.txt)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/higher_order_diagonalization/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
