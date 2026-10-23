# Research reference: seventh_constructor

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 22 |
| Python / Lean source files | 11 / 4 |
| Test files / statically named test definitions | 4 / 18 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/verify_lean.py) | Verify Lean 4 formalization receipts for research/seventh_constructor. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/verify_sources.py) | Verify this tree's source manifest against the repository. |

## Reports, assumptions, claims, and operating notes

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/FINDINGS.md): FINDINGS: The 7th Constructor (Conservative In-Place Exchange) and Movegraph 1-Cycles; VERDICT; THE 1-CYCLE SPECTRUM; THE VALUATION COST; WHAT WOULD HAVE CHANGED OUR MIND

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [python/conservative_grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/conservative_grammar.py) | Conservative 7th constructor (e_swap) grammar, preconditions, and transition semantics. Names: SwapWitness, cardinal_potential, admitting_regime, check_swap_preconditions, step_swap, extended_step, verify_cardinality_preservation, verify_swap_involution, verify_isomorphism_preservation |
| [python/movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/movegraph.py) | Extended movegraph construction, cycle detection, and 1-chain complex analysis. Names: MoveEdge, Movegraph, QuotientProjectionReport |
| [python/valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/valuation_pricing.py) | Operational valuation and pricing of the 7th constructor under mu1 and mu2. Names: capability_cost_mu1, transition_cost_mu2, evaluate_trajectory_costs, verify_coboundary_identity, evaluate_cycle_circulation, CycleCirculationReport |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ConservativeGrammar.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/ConservativeGrammar.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/Inventory.lean)
- [lean/MovegraphTopology.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/MovegraphTopology.lean)
- [lean/OperationalPricing.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/OperationalPricing.lean)

## Test source map

- [python/tests/test_conservative_grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_conservative_grammar.py): 7 statically named test definitions.
- [python/tests/test_movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_movegraph.py): 5 statically named test definitions.
- [python/tests/test_valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_valuation_pricing.py): 4 statically named test definitions.
- [python/tests/test_verify_lean_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_verify_lean_reports.py): 2 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/FINDINGS.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/SOURCE_MANIFEST.json)
- [lean/ConservativeGrammar.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/ConservativeGrammar.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/Inventory.lean)
- [lean/MovegraphTopology.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/MovegraphTopology.lean)
- [lean/OperationalPricing.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/OperationalPricing.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/lean/lean-toolchain)
- [python/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/__init__.py)
- [python/conservative_grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/conservative_grammar.py)
- [python/movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/movegraph.py)
- [python/tests/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/__init__.py)
- [python/tests/test_conservative_grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_conservative_grammar.py)
- [python/tests/test_movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_movegraph.py)
- [python/tests/test_valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_valuation_pricing.py)
- [python/tests/test_verify_lean_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/tests/test_verify_lean_reports.py)
- [python/valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/python/valuation_pricing.py)
- [receipts/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/receipts/lean.json)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/receipts/lean_axioms.txt)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/seventh_constructor/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
