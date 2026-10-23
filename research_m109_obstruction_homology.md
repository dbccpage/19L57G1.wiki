# Research reference: m109_obstruction_homology

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 15 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/m109_obstruction_homology/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/README.md):

> This package formalizes, implements, and verifies higher chain complexes, boundary and coboundary nilpotency, exact rational homology and cohomology computation over $\mathbb{Q}$, and obstruction classes detecting non-trivial circulation on discrete relational move complexes.
>
> - `homology.py`: Python engine implementing exact rational linear algebra over $\mathbb{Q}$, graded chain complexes $C_k$, dual cochain complexes $C^k$, Betti numbers $\beta_k = \dim H_k(C; \mathbb{Q}) = \dim H^k(C; \mathbb{Q})$, discrete Stokes-Cartan evaluation, canonical complex builders ($S^1$, $T^2$, $S^2$, $D^3$), and Target 7 move complex scaling.
> - `tests/test_homology.py`: Comprehensive test suite covering 14 test cases spanning linear algebra, nilpotency, duality, alternating Betti sum invariants, obstruction detection, and Target 7 integration.
> - `lean/ObstructionHomology.lean`: Constructive core Lean 4 formalization containing 12 theorems verifying chain and coboundary nilpotency, discrete relational square boundaries, Stokes duality, and the native commitment-growth obstruction witness.
> - `lean/Inventory.lean`: Theorem census and axiom audit confirming all theorems evaluate within `{propext, Quot.sound}`.
> - `verify.py`: Top-level verification harness executing source hygiene checks, pytest suite, `lake build`, and Lean axiom verification, emitting `evidence/receipt.json`.
> - `CLAIMS.md`: Claims ledger observing the Claim Hygiene Rule.
>
> To execute the automated verification harness and regenerate `evidence/receipt.json`:

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/verify.py) | Verification harness for Target M109 Higher Chain Complexes & Obstruction Homology. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/verify_sources.py) | Source verification for research/m109_obstruction_homology. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/CLAIMS.md): Claims Ledger: Target M109 (Higher Chain Complexes & Obstruction Homology); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/README.md): Target M109: Higher Chain Complexes & Obstruction Homology; Components; Running Verification

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [homology.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/homology.py) | Higher Chain Complexes & Obstruction Homology (Target M109). Names: to_fraction, to_fraction_matrix, zero_matrix, identity_matrix, matrix_transpose, matrix_mul, matrix_vector_mul, vector_dot, is_zero_matrix, rref, matrix_rank, kernel_basis, column_space_basis, quotient_basis, HomologyGroup, CohomologyGroup, ObstructionReport, GradedChainComplex, DualCochainComplex, analyze_obstruction, build_cycle_complex, build_torus_complex, build_cubical_cavity_complex, CommutingSquare, extract_pure_squares, build_target7_complex, evaluate_target7_native_candidates |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/lean/Inventory.lean)
- [lean/ObstructionHomology.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/lean/ObstructionHomology.lean)

## Test source map

- [tests/test_homology.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/tests/test_homology.py): 15 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/evidence/receipt.json)
- [homology.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/homology.py)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/lean/Inventory.lean)
- [lean/ObstructionHomology.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/lean/ObstructionHomology.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/pyproject.toml)
- [tests/test_homology.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/tests/test_homology.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m109_obstruction_homology/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
