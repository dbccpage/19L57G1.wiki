# Research reference: m114_solver_adapter

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 43 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/m114_solver_adapter/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/README.md):

> Target M114 / SP-03 provides an operational solver boundary adapter mapping external constraint problems into an endogenous demand-and-refusal lifecycle without host oracles or external unpinned solvers.
>
> The package supports four constraint problem classes:
>
> 1. **Linear Feasibility**: Quantifier-free linear rational inequalities $A x \le b$ over $\mathbb{Q}^n$.
> 2. **Bounded SMT**: Linear inequalities with explicit lower and upper rational variable bounds $l_j \le x_j \le u_j$.
> 3. **Propositional SAT in CNF**: Mapped to 0-1 linear inequalities with boolean variable restrictions.
> 4. **Bounded Integer Linear Feasibility**: Bounded integer point search with integrality constraints.
>
> To satisfy correction C06 (*"A solved separation demand is not every solver's completed job"*), the solver adapter does not emit ungrounded boolean stamps. Every decision is certified by an exact rational receipt in `fractions.Fraction`:
>
> - **Primal Feasibility Receipt (`PrimalReceipt`)**:
>   - Exact rational witness vector $x^* \in \mathbb{Q}^n$.
>   - Independent $O(m \cdot n)$ verification checking $A x^* \le b$, variable bounds, and boolean/integer constraints.
>   - Verification failure raises `InvalidPrimalCertificateError`.
> - **Dual Infeasibility Receipt (`DualReceipt`)**:
>   - Exact non-negative rational multiplier vector $y \in \mathbb{Q}_{\ge 0}^m$.
>   - Certified Farkas separating hyperplane: $\sum_{i=1}^m y_i A_{ij} = 0$ for all variables $j$, and $\sum_{i=1}^m y_i b_i = c < 0$.
>   - Certifies that $0 \le c < 0$, a direct contradiction refuting the existence of any solution.
>   - Verification failure raises `InvalidDualCertificateError`.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/verify.py) | Verification and governance harness for Target M114 / SP-03: Solver Adapter & Bounded Search. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/verify_sources.py) | Source verification for research/m114_solver_adapter. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/CLAIMS.md): Claims Ledger: Target M114 / SP-03 (Solver Adapter & Bounded Search); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/README.md): Target M114 / SP-03: Solver Adapter & Bounded Search; 1. Overview & Scope; 2. Certified Exact Rational Duality Receipts in $\mathbb{Q}$; 3. Explicit Typed Refusal & State Preservation; 4. Constructive Lean 4 Formalization

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [solver_adapter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/solver_adapter.py) | Operational Solver Boundary Adapter & Bounded Search Engine (Target M114 / SP-03). Names: ProblemType, RefusalReason, ConstraintSense, SolverAdapterError, InvalidPrimalCertificateError, InvalidDualCertificateError, VariableBound, Constraint, ConstraintProblem, PrimalReceipt, DualReceipt, IntegerInfeasibilityReceipt, SolverState, SolverRefusal, StepResult, SolverAdapter |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/lean/Inventory.lean)
- [lean/SolverAdapter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/lean/SolverAdapter.lean)

## Test source map

- [tests/test_solver_adapter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/tests/test_solver_adapter.py): 43 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/evidence/receipt.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/lean/Inventory.lean)
- [lean/SolverAdapter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/lean/SolverAdapter.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/pyproject.toml)
- [solver_adapter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/solver_adapter.py)
- [tests/test_solver_adapter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/tests/test_solver_adapter.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m114_solver_adapter/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
