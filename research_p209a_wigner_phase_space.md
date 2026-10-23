# Research reference: p209a_wigner_phase_space

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 21 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p209a_wigner_phase_space/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/README.md):

> This research package combines exact Python calculations for discrete `phase_space` examples in dimensions 3 and 5 with a narrower Lean development of explicit parity, shift, eigenstate, and rational-value facts. The Lean negativity lemma compares a separately defined value of $-1/p$ with zero; it does not derive that value from a density operator and `phase_point` frame.
>
> AuthorityEffect: None.
> Axiom Scope: Constructive core Lean 4; `#print axioms` strictly within `{propext, Quot.sound}`; zero `Classical.choice`; zero `mathlib`.
>
> ---
>
> The cited Lean file checks parity eigenstate and expectation facts separately, then defines these negative rational point values. A Lean bridge from its parity expectation to the Wigner value remains to be established.
>
> ---

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/verify.py) | Verification and governance harness for Target P209a: Discrete Wigner Phase_Spaces. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/verify_sources.py) | Source verification for research/p209a_wigner_phase_space. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/CLAIMS.md): Claims Ledger: Discrete Wigner Phase_Spaces on Odd_Prime Dimensions (Target P209a); CL-P209A-01: Parity Reflection Involution and Tracial Normalization; CL-P209A-02: Translation and Clock Operator Orders on Discrete Grids; CL-P209A-03: Gross Phase_Space Covariance; CL-P209A-04: Completeness and Orthogonality of Phase_Point Operators
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/README.md): Target P209a: Discrete Wigner Phase_Spaces on Odd_Prime Dimensions; Overview; Core Theorems & Implementations; 1. Parity Reflection Operator and Gross Phase_Space Covariance; 2. Discrete Weyl Displacements and Gross Phase_Point Operators

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [wigner_phase_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/wigner_phase_space.py) | Discrete Wigner Phase_Spaces on Odd_Prime Dimensions. Names: CyclotomicPrime, ExactMatrix, discrete_shift, discrete_clock, parity_operator, matrix_power, displacement_operator, phase_point_operator, ket_zero_density, ket_plus_density, ket_magic_density, discrete_wigner_point, discrete_wigner_distribution, reconstruct_state, verify_parity_involution, verify_gross_covariance, verify_completeness, trace_prod, verify_orthogonality |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/lean/Inventory.lean)
- [lean/WignerPhaseSpace.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/lean/WignerPhaseSpace.lean)

## Test source map

- [tests/test_wigner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/tests/test_wigner.py): 21 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/evidence/receipt.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/lean/Inventory.lean)
- [lean/WignerPhaseSpace.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/lean/WignerPhaseSpace.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/pyproject.toml)
- [tests/test_wigner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/tests/test_wigner.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/verify_sources.py)
- [wigner_phase_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p209a_wigner_phase_space/wigner_phase_space.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
