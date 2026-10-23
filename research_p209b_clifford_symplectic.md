# Research reference: p209b_clifford_symplectic

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 18 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p209b_clifford_symplectic/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/README.md):

> This research package studies explicit finite modular matrices. Lean proves facts about six listed $2\times2$ matrices over the two-element field, including determinant, form preservation, and closure of the generated family. Python also enumerates 24 determinant-one matrices modulo 3. Neither layer constructs a Clifford-to-symplectic quotient, a code-preserving transversal gate family, or a density obstruction in a topological group.
>
> AuthorityEffect: None.
> Axiom Scope: Constructive core Lean 4; `#print axioms` strictly within `{propext, Quot.sound}`; zero `Classical.choice`; zero `mathlib`.
>
> ---
>
> The package establishes:
>
> - All 6 matrices have determinant $1 \pmod 2$.
> - All 6 matrices are mutually distinct and preserve the symplectic form.
> - Python evaluates their action on the 3 non-zero vectors. The cited Lean theorem proves closure in the explicitly listed six-matrix predicate; it does not construct a permutation-group isomorphism.
>
> ---

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/verify.py) | Verification and governance harness for Target P209b: Discrete Clifford Group & Symplectic Geometry. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/verify_sources.py) | Source verification for research/p209b_clifford_symplectic. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/CLAIMS.md): Claims Ledger: Discrete Clifford Group & Symplectic Geometry (Target P209b); CL-P209B-01: Form Preservation for Six Explicit Matrices Modulo 2; CL-P209B-02: Closure of six explicit matrices modulo 2; CL-P209B-03: Enumerated determinant-one matrices modulo 3; CL-P209B-04: Closure of the Explicit Generated Family
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/README.md): Target P209b: Discrete Clifford Group & Symplectic Geometry; Overview; Core Theorems & Implementations; 1. Canonical Symplectic Form Preservation over F_p^2; 2. Six explicit form-preserving matrices modulo 2

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [clifford_symplectic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/clifford_symplectic.py) | Discrete Clifford Group quotient and finite symplectic geometry (Target P209b). Names: omega, Matrix2, get_sp2_f2_generators, build_sp2_f2_elements, get_sp2_f2_multiplication_table, build_sp2_f3_elements, get_sp2_f3_multiplication_table, get_sp2_f3_generators, generate_group_from_generators, compute_order_spectrum, eastin_knill_obstruction_analysis |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/CliffordSymplectic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/lean/CliffordSymplectic.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/lean/Inventory.lean)

## Test source map

- [tests/test_clifford.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/tests/test_clifford.py): 18 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/SOURCE_MANIFEST.json)
- [clifford_symplectic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/clifford_symplectic.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/evidence/receipt.json)
- [lean/CliffordSymplectic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/lean/CliffordSymplectic.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/pyproject.toml)
- [tests/test_clifford.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/tests/test_clifford.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209b_clifford_symplectic/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
