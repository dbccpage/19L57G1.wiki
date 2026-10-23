# Research reference: g013_trace_calculus

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 12 / 6 |
| Test files / statically named test definitions | 5 / 21 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/g013_trace_calculus/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/README.md):

> Target G013 of Genesis Cohort 4 defines typed traces, proposed 2-cell syntax, endpoint factorization, observer trace congruence, and additive trace prices. Its higher-cell syntax is an exploratory presentation, not yet a strict 2-category of guarded native transitions.
>
> In operational and categorical foundations of computation, execution paths between configurations are modeled as directed 1-cells, while computational equivalence between distinct execution routes sharing identical endpoints is mediated by higher 2-cells.
>
> This package provides:
>
> 1. **0-Cells and 1-Cells**: Discrete state structures and chained transition traces with composition and replay execution semantics.
> 2. **Higher 2-Cells**: Constructors between parallel traces, including a constructor for any two parallel two-step routes, together with vertical and horizontal composition syntax. The interchange relation is declared as a constructor of `EqCell2`; independence of the steps is not a premise.
> 3. **Endpoint Factorization**: Constructive formalization showing that future state trajectories from past histories factor through the terminal 0-cell endpoint (`future_factors_through_endpoint`).
> 4. **Observer Trace Congruence**: Formalization of observer projections where states indistinguishable under observation preserve identical future continuation readouts without unrecorded residuals.
> 5. **Additive Trace Prices**: Valuations additive under concatenation. The diamond price lemma assumes equal costs on its two branches.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/verify.py) | Master Verification Script for G013 Coherent Trace Calculus. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/verify_sources.py) | Source verification for research/g013_trace_calculus. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/CLAIMS.md): CLAIMS — G013 Coherent Trace Calculus & Higher Cell Algebra; Authority & Integrity Posture; Claim Ledger; 1. 0-Cells and 1-Cells (Traces); 2. Higher 2-Cells and Replay Equivalences
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/README.md): G013 — Coherent Trace Calculus & Higher Cell Algebra; Overview; Artifact Scope & Claim Discipline; 1. What This Artifact Supports; 2. What This Artifact Does Not Support

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [congruence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/congruence.py) | Observer trace congruence and residual-free quotient dynamics. Names: ObservationProjection, TransitionSystem, CongruenceClass, ResidualAudit, check_observer_trace_congruence, compute_congruence_partition, audit_observer_residuals |
| [factorization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/factorization.py) | Endpoint factorization theorem and graph regime sweeps. Names: FactorizationWitness, witness_endpoint_factorization, GraphRegimeGenerator, sweep_factorization_grid |
| [higher_cell.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/higher_cell.py) | Higher 2-cells representing replay equivalences between computational routes. Names: Cell2Kind, Cell2, v_compose, h_compose, verify_interchange_law, ReplayEquivalence |
| [price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/price.py) | Additive price cocycles on traces and 2-cell homotopy price invariance. Names: PriceCocycle, HomotopyPriceAudit, audit_2cell_homotopy_invariance |
| [trace.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/trace.py) | 0-cells (states), 1-cells (execution traces), and replay mechanics. Names: State, Transition, Trace |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Congruence.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Congruence.lean)
- [lean/Factorization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Factorization.lean)
- [lean/HigherCell.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/HigherCell.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Inventory.lean)
- [lean/Price.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Price.lean)
- [lean/Trace.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Trace.lean)

## Test source map

- [tests/test_endpoint_factorization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_endpoint_factorization.py): 4 statically named test definitions.
- [tests/test_higher_cells.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_higher_cells.py): 4 statically named test definitions.
- [tests/test_observer_congruence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_observer_congruence.py): 3 statically named test definitions.
- [tests/test_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_price.py): 4 statically named test definitions.
- [tests/test_trace.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_trace.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/SOURCE_MANIFEST.json)
- [congruence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/congruence.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/evidence/receipt.json)
- [factorization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/factorization.py)
- [higher_cell.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/higher_cell.py)
- [lean/Congruence.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Congruence.lean)
- [lean/Factorization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Factorization.lean)
- [lean/HigherCell.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/HigherCell.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Inventory.lean)
- [lean/Price.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Price.lean)
- [lean/Trace.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/Trace.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/lean/lean-toolchain)
- [price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/price.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/pyproject.toml)
- [tests/test_endpoint_factorization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_endpoint_factorization.py)
- [tests/test_higher_cells.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_higher_cells.py)
- [tests/test_observer_congruence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_observer_congruence.py)
- [tests/test_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_price.py)
- [tests/test_trace.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/tests/test_trace.py)
- [trace.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/trace.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g013_trace_calculus/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
