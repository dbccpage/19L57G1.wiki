# Research reference: p209d_nonclassical_horizons

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 20 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p209d_nonclassical_horizons/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/README.md):

> This research package contains finite symplectic-tableau examples, three explicitly defined Wigner-value tables in dimension 3, and arithmetic for a declared doubling branch-count recurrence. Its Lean statements do not prove a general simulator correctness theorem, a characterization of all non-negative states, or a lower bound on simulation complexity.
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
> To refresh the evidence receipt:
>
> ```bash
> python verify.py --write
> ```

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/verify.py) | Verification and governance harness for Target P209d: Non-Classicality Horizons & Gottesman-Knill Boundary. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/verify_sources.py) | Source verification for research/p209d_nonclassical_horizons. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/CLAIMS.md): Claims Ledger: Non-Classicality Horizons & Gottesman-Knill Boundary (Target P209d); CL-P209D-01: Symplectic Tableau Representation and Commutativity Invariant; CL-P209D-02: Clifford Group Symplectic Automorphisms and Invariant Preservation; CL-P209D-03: Comparison of Three Explicit Dimension-3 Tables; CL-P209D-04: Arithmetic of a Declared Doubling
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/README.md): Target P209d: Non-Classicality Horizons & Gottesman-Knill Boundary; Overview; Core Theorems & Implementations; 1. Python symplectic tableau model and explicit Lean identities; 2. Explicit Dimension-3 Wigner Tables

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [horizons.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/horizons.py) | Non-Classicality Horizons & Gottesman-Knill Boundary (Target P209d). Names: MagicStateType, BitMatrix, mat_mul, mat_add, mat_sub, mat_scale, mat_trace, mat_adjoint, mat_kron, mat_pow, mat_vec_mul, outer_product, vec_norm, pauli_mult_phase, SymplecticTableau, PhaseSpaceCarrier, StabilizerMixture |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/lean/Inventory.lean)
- [lean/NonclassicalHorizons.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/lean/NonclassicalHorizons.lean)

## Test source map

- [tests/test_horizons.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/tests/test_horizons.py): 20 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/evidence/receipt.json)
- [horizons.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/horizons.py)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/lean/Inventory.lean)
- [lean/NonclassicalHorizons.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/lean/NonclassicalHorizons.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/pyproject.toml)
- [tests/test_horizons.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/tests/test_horizons.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209d_nonclassical_horizons/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
