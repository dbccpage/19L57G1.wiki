# Research reference: p209c_stabilizer_codes

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 29 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p209c_stabilizer_codes/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/README.md):

> This package combines exact Python calculations for three finite code examples with Lean theorems about explicit Pauli-string commutation, selected transversal mappings, and seven X-error syndrome evaluations. The cited Lean file contains no projector, decoder, codespace-dimension, or code-distance theorem.
>
> Target P209c establishes:
>
> 1. **Pauli String Algebra & Discrete Carriers**:
>    - Exact integer and Pauli string arithmetic over discrete two-level state carriers.
>    - Exact multiplication, Kronecker tensor products, and commutation relations via binary symplectic vector coordinates.
> 2. **Three-Carrier Bit-Flip Code [[3, 1, 1]]**:
>    - Stabilizer generators: $S_1 = ZZI$, $S_2 = IZZ$.
>    - Encoded logical operators: $Z_L = ZZZ$, $X_L = XXX$.
>    - Four distinct syndrome signatures diagnosing single bit-flip operations.
> 3. **Four-Carrier CSS Torus Code [[4, 2, 2]]**:
>    - Dual stabilizers $S_Z = ZZZZ$ and $S_X = XXXX$ on a periodic 2-torus.
>    - Two independent logical carrier algebras:
>      $(Z_{L1} = ZZII, X_{L1} = XIXI)$ and $(Z_{L2} = ZIZI, X_{L2} = XXII)$.
>    - Distance-2 error detection across all 12 single-carrier Pauli operators.
> 4. **Steane [[7, 1, 3]] CSS Code on the Fano Plane $PG(2, 2)$**:
>    - 6 weight-4 generators constructed from 3 dual lines of the Fano plane.
>    - Even pairwise intersection cardinalities ($|h_i \cap h_j| = 2 \equiv 0 \pmod 2$) algebraically enforcing generator commutativity.
>    - Logical operators $X_L = X^{\otimes 7}, Z_L = Z^{\otimes 7}$.
>    - Transversal Hadamard operational step $H^{\otimes 7}$ preserving the stabilizer group and interchanging logical $X_L \leftrightarrow Z_L$.
>    - Python diagnosis and correction examples for 21 single-carrier Pauli errors; Lean checks seven explicit X-error syndromes.
> 5. **Python Stabilizer Projection Operator**:
>    - Exact matrix checks for the evaluated groups using $\Pi_S = \frac{1}{|S|} \sum_{M \in S} M$; no corresponding Lean projector theorem is cited.
> 6. **Constructive Formalization**:
>    - Core Lean 4 formalization with 100 verified theorems.
>    - Axiom dependency strictly contained in `{propext, Quot.sound}` (zero `Classical.choice`, zero `mathlib`, zero `sorry`/`admit`).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/verify.py) | Verification and governance harness for Target P209c: Stabilizer Error-Correcting Codes on Affine Grids. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/verify_sources.py) | Source verification for research/p209c_stabilizer_codes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/CLAIMS.md): Claims Ledger: Stabilizer Error-Correcting Codes on Affine Grids (Target P209c); CL-P209C-01: Three-Carrier Bit-Flip Code [[3, 1, 1]]; CL-P209C-02: Four-Carrier CSS Torus Code [[4, 2, 2]]; CL-P209C-03: Steane [[7, 1, 3]] CSS Code on Fano Plane Geometry; CL-P209C-04: Transversal Hadamard Gate Preservation
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/README.md): Genesis Target P209c: Stabilizer Error-Correcting Codes on Affine Grids; Overview; Directory Structure; Verification & Commands; 1. Run full verification harness (source hygiene, pytest, Lean build, axiom audit, receipt)

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [stabilizer_codes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/stabilizer_codes.py) | Exact Integer and Pauli String Stabilizer Error-Correcting Codes. Names: GaussianRational, int_identity_matrix, int_zero_matrix, int_matrix_multiply, int_matrix_add, int_matrix_scale, int_matrix_trace, int_kronecker_product, matrix_multiply, int_matrix_commutator, matrix_commutator, kronecker_product, Pauli, PauliString, generate_stabilizer_group, stabilizer_sum_int_matrix, check_projection_idempotence, stabilizer_codespace_dimension, BitFlipCode3, TorusCode4, SteaneCode7 |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/lean/Inventory.lean)
- [lean/StabilizerCodes.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/lean/StabilizerCodes.lean)

## Test source map

- [tests/test_stabilizer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/tests/test_stabilizer.py): 29 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/evidence/receipt.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/lean/Inventory.lean)
- [lean/StabilizerCodes.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/lean/StabilizerCodes.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/pyproject.toml)
- [stabilizer_codes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/stabilizer_codes.py)
- [tests/test_stabilizer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/tests/test_stabilizer.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209c_stabilizer_codes/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
