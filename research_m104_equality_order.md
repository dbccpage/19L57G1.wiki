# Research reference: m104_equality_order

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 6 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/m104_equality_order/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/README.md):

> This package formalizes and verifies the separation of four equality layers (presentation, definitional, propositional, observational) and three derived operational orders (reachability, observer refinement, trace cost).
>
> - `equality_order.py`: Python engine implementing terms, normal form evaluation, hidden sector carriers, quotient price invariance, and the three derived orders.
> - `tests/test_equality_order.py`: Unit test suite covering equality layer separations, quotient invariance, preorder/poset properties, and order non-conflation.
> - `lean/EqualityOrder.lean`: 100% constructive core Lean 4 formalization with 12 theorems verifying layer hierarchy, separation witnesses, order reflexivity/transitivity, and non-conflation.
> - `lean/Inventory.lean`: Theorem census and axiom verification confirming zero external axioms.
> - `verify.py`: Top-level verification harness executing source hygiene, pytest, lake build, and axiom audits.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/verify.py) | Verification harness for Target M104/M107 Equality Layers & Order Family. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/verify_sources.py) | Source verification for research/m104_equality_order. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/CLAIMS.md): Claims Ledger: Target M104 / M107 (Coherent Equality Layers & Order Family); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/README.md): Target M104 / M107: Coherent Equality Layers & Derived Order Family; Components; Running Verification

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [equality_order.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/equality_order.py) | Target M104 / M107: Coherent Equality Layers & Derived Order Family. Names: SyntaxTerm, evaluate_term, is_definitially_equal, ProofStep, PropositionalPath, StateWithHiddenSector, AdmittedObserver, is_observationally_equivalent, ExecutionTrace, reachability_leq, observer_refinement_leq, cost_leq, verify_m104_m107_invariants |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/EqualityOrder.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/lean/EqualityOrder.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/lean/Inventory.lean)

## Test source map

- [tests/test_equality_order.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/tests/test_equality_order.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/SOURCE_MANIFEST.json)
- [equality_order.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/equality_order.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/evidence/receipt.json)
- [lean/EqualityOrder.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/lean/EqualityOrder.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/pyproject.toml)
- [tests/test_equality_order.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/tests/test_equality_order.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m104_equality_order/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
