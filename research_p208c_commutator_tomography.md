# Research reference: p208c_commutator_tomography

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 16 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p208c_commutator_tomography/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/README.md):

> This research package combines Lean theorems for integer matrices and explicit dimension-3 and dimension-4 basis tables with exact Python examples of finite tomography. The Lean commutator obstruction is over `Int`; this package does not contain a characteristic-zero-field parameterization or a Lean tomography theorem.
>
> AuthorityEffect: None.
> Axiom Scope: Constructive core Lean 4; `#print axioms` strictly within `{propext, Quot.sound}`; zero `Classical.choice`; zero `mathlib`.
>
> ---
>
> ---
>
> Run the comprehensive verification harness:
>
> ```bash
> python verify.py --check
> ```
>
> This harness executes:
>
> 1. Source hygiene audit (enforces absence of `sorry`, `admit`, `unsafe`, `partial`, `axiom`, and watched terms).
> 2. Pytest suite across `tests/test_tomography.py` (15 tests. Correction, 2026-09-24: this said 10 unit and property tests, already stale at 12 before three negative tests were added).
> 3. Lean 4 package build via `lake build`.
> 4. Metatheoretic theorem census and axiom verification in `Inventory.lean` (73 theorems verified within `{propext, Quot.sound}`).
> 5. Validates `evidence/receipt.json`.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/verify.py) | Verification and governance harness for Target P208c: Finite Commutator Obstruction & Discrete MUB Tomography. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/verify_sources.py) | Source verification for research/p208c_commutator_tomography. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/CLAIMS.md): Claims Ledger: Finite Commutator Obstruction & Discrete MUB Tomography (Target P208c); CL-P208C-01: Finite-Dimensional Commutator Trace Obstruction; CL-P208C-02: Multi-Locus Microcausality on Composite Carriers; CL-P208C-03: Discrete Mutually Unbiased Bases in Dimension d = 3; CL-P208C-04: Discrete Mutually Unbiased Bases in Dimension d = 4
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/README.md): Target P208c: Finite Commutator Obstruction & Discrete MUB Tomography; Overview; Core Theorems & Implementations; 1. Finite-Dimensional Commutator Trace Obstruction; 2. Multi-Locus Microcausality on Composite Carriers

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [tomography.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/tomography.py) | Finite Commutator Obstruction & Discrete MUB Tomography. Names: Cyclotomic3, GaussianRational, identity_matrix, zero_matrix, matrix_multiply, matrix_trace, matrix_add, matrix_sub, matrix_scale, matrix_adjoint, matrix_commutator, kronecker_product, vector_dot, vector_outer_product, commutator_trace, commutator_obstruction_gap, verify_canonical_commutation_obstruction, discrete_shift_operator, discrete_clock_operator_dim3, discrete_clock_operator_dim4, verify_microcausality_bipartite, construct_mubs_dim3, construct_mub_projectors_dim3, construct_mubs_dim4, construct_mub_projectors_dim4, verify_mub_pairwise_overlap, measure_mub_probabilities, reconstruct_state_from_probabilities, solve_linear_system_exact, reconstruct_state_linear_inversion |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/CommutatorTomography.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/lean/CommutatorTomography.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/lean/Inventory.lean)

## Test source map

- [tests/test_tomography.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/tests/test_tomography.py): 16 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/evidence/receipt.json)
- [lean/CommutatorTomography.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/lean/CommutatorTomography.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/pyproject.toml)
- [tests/test_tomography.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/tests/test_tomography.py)
- [tomography.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/tomography.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208c_commutator_tomography/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
