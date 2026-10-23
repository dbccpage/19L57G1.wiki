# Research reference: concurrency

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 10 / 5 |
| Test files / statically named test definitions | 4 / 26 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/concurrency/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/README.md):

> Package `research/concurrency/` implements Requirement R2 of Cohort 3:
>
> - **W06 (Observer Record Exchange)**: Two observers with projected observations, symmetry agreement, represented message transmission, and causal decision divergence.
> - **W07 (Interaction Dependency Graph & Commuting Squares)**: Operational independence squares ($S_1 \circ S_2 = S_2 \circ S_1$) for disjoint footprints, failing squares for interfering operations, and derived interaction graphs without background spatial metrics.
>
> ---

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/verify.py) | Verification and governance harness for Requirement R2 (Target B Concurrency). |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/verify_sources.py) | Source verification for research/concurrency. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/CLAIMS.md): Claims Ledger: Concurrency & Observers (Requirement R2 / W06, W07); CL-CC-01: Multi-Locus Product Carrier Bijective Representation; CL-CC-02: Derived Interaction Dependency Graph Without Spatial Metric; CL-CC-03: Operational Independence Commuting Squares; CL-CC-04: Non-Commuting Failing Squares (Operational Conflict)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/README.md): Concurrency & Observers: W06, W07 & Target B Operational Substrate; Architecture & File Layout; Mathematical Formalization; 1. Multi-Locus Carrier ($L_1 \times L_2 \times M$); 2. Interaction Dependency Graph

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/carrier.py) | Multi-locus product carrier: L1 x L2 x M. Names: State3, pack3, unpack3, proj1, proj2, proj_m, update_l1, update_l2, update_m, swap, generate_state_grid |
| [commute.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/commute.py) | Commuting squares and operational conflict. Names: commutes, find_commute_counterexample, op_write1, op_write2, op_read_m_write_l1, op_inc_m, op_read_l1_write_m, op_read_m_write_l2, make_coord_update |
| [footprint.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/footprint.py) | Operational footprints and derived interaction dependency graph. Names: Locus, Footprint, locus_interferes, interferes, is_disjoint, OperationRecord, DependencyGraph |
| [observer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/observer.py) | W06 Observer record exchange simulation and formalization mirror. Names: is_symmetric, Observer, transmit_l1, transmit_val, receive_m, exchange_round, local_step_l1, run_symmetric_agreement_experiment, run_decision_divergence_experiment, run_negative_control_experiment |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Carrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/Carrier.lean)
- [lean/CommuteSquare.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/CommuteSquare.lean)
- [lean/Footprint.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/Footprint.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/Inventory.lean)
- [lean/ObserverExchange.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/ObserverExchange.lean)

## Test source map

- [tests/test_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_carrier.py): 8 statically named test definitions.
- [tests/test_commute_squares.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_commute_squares.py): 5 statically named test definitions.
- [tests/test_footprint.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_footprint.py): 6 statically named test definitions.
- [tests/test_observer_exchange.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_observer_exchange.py): 7 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/SOURCE_MANIFEST.json)
- [carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/carrier.py)
- [commute.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/commute.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/evidence/receipt.json)
- [footprint.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/footprint.py)
- [lean/Carrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/Carrier.lean)
- [lean/CommuteSquare.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/CommuteSquare.lean)
- [lean/Footprint.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/Footprint.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/Inventory.lean)
- [lean/ObserverExchange.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/ObserverExchange.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/lean/lean-toolchain)
- [observer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/observer.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/pyproject.toml)
- [tests/test_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_carrier.py)
- [tests/test_commute_squares.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_commute_squares.py)
- [tests/test_footprint.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_footprint.py)
- [tests/test_observer_exchange.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/tests/test_observer_exchange.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/concurrency/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
