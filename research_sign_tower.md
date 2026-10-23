# Research reference: sign_tower

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 25 |
| Python / Lean source files | 14 / 6 |
| Test files / statically named test definitions | 5 / 26 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/verify_lean.py) | Build this tree's Lean package and check every theorem's axioms against a census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/verify_sources.py) | Source verification for research/sign_tower. |

## Reports, assumptions, claims, and operating notes

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/FINDINGS.md): Findings: The Sign Tower (Prompt B); VERDICT; Detailed Verdict Breakdown; THE OBSTRUCTION CLASS; THE GENERATOR

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [python/carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/carrier.py) | Carrier action, orbit invariance, and witness sign inversion analysis. Names: perm_sign, rename_regime, verify_carrier_orbit_invariance, analyze_witness_parity |
| [python/history.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/history.py) | History action, commutativity taxonomy, trace monoid, and parity balance. Names: classify_adjacent_pair, enumerate_valid_executions, verify_data_replay_erasure, analyze_form_fiber_parity |
| [python/movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/movegraph.py) | Movegraph potential monotonicity, acyclicity, and witness exchange refutation. Names: cardinal_potential, capability_cost_mu1, verify_constructor_monotonicity, build_reachability_dag, verify_exchange_inexpressibility |
| [python/obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/obstruction.py) | Presentation-to-quotient non-descent certificate and mod-2 Coxeter homology. Names: evaluate_potential_descent, mod2_coxeter_boundary_check, rational_maschke_collapse, capability_cost_coboundary_check |
| [python/scale_dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/scale_dynamics.py) | Scale recursion premise obstruction, Cantor thread dynamics, and positivity gap. Names: bond, stage_dimension, rank_defect, verify_rectangular_rank_defect, twin_lo, twin_hi, verify_twin_separation, verify_regime_reflection_no_alphabet_map, verify_kolmogorov_cylinder_consistency |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Carrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Carrier.lean)
- [lean/History.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/History.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Inventory.lean)
- [lean/Movegraph.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Movegraph.lean)
- [lean/Obstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Obstruction.lean)
- [lean/ScaleDynamics.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/ScaleDynamics.lean)

## Test source map

- [python/tests/test_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_carrier.py): 5 statically named test definitions.
- [python/tests/test_history.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_history.py): 6 statically named test definitions.
- [python/tests/test_movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_movegraph.py): 5 statically named test definitions.
- [python/tests/test_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_obstruction.py): 5 statically named test definitions.
- [python/tests/test_scale_dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_scale_dynamics.py): 5 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/FINDINGS.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/SOURCE_MANIFEST.json)
- [lean/Carrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Carrier.lean)
- [lean/History.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/History.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Inventory.lean)
- [lean/Movegraph.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Movegraph.lean)
- [lean/Obstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/Obstruction.lean)
- [lean/ScaleDynamics.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/ScaleDynamics.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/lean/lean-toolchain)
- [python/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/__init__.py)
- [python/carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/carrier.py)
- [python/history.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/history.py)
- [python/movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/movegraph.py)
- [python/obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/obstruction.py)
- [python/scale_dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/scale_dynamics.py)
- [python/tests/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/__init__.py)
- [python/tests/test_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_carrier.py)
- [python/tests/test_history.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_history.py)
- [python/tests/test_movegraph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_movegraph.py)
- [python/tests/test_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_obstruction.py)
- [python/tests/test_scale_dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/python/tests/test_scale_dynamics.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/sign_tower/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
