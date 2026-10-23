# Research reference: m108_internal_algebra

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 18 |
| Python / Lean source files | 8 / 2 |
| Test files / statically named test definitions | 1 / 21 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/m108_internal_algebra/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/README.md):

> Constructive mathematical architecture and verification suite for internal universal algebra, free algebraic constructions, internal homomorphisms, congruence relations, and quotient algebraic structures.
>
> ---
>
> ---
>
> The inventory in `lean/Inventory.lean` names 14 theorem reports from the
> formalization under `lean/InternalAlgebra.lean`.
>
> 2026-09-19: the earlier wording that this module "contains 14 theorems" is
> withdrawn as a complete count. A local compiled-module census found 58
> theorem constants with non-internal names, including generated declarations;
> 44 are outside the report list. The unreported source theorems include
> `evalSum_nil`, `factorMap_map_one`, and `freeMonoidLift_nil`.
> The table describes the 14 named reports only:

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/verify.py) | Verification harness for Target M108 General Internal Universal Algebra. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/verify_sources.py) | Source verification for research/m108_internal_algebra. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/CLAIMS.md): Claims Ledger: Target M108 (General Internal Universal Algebra); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/README.md): Target M108: General Internal Universal Algebra; 1. Mathematical Architecture; A. Constructive Internal Arithmetic ('algebra.py'); B. Signatures, Terms, and Equations; C. Free Algebraic Constructions

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [algebra.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/algebra.py) | Target M108: General Internal Universal Algebra. |
| [arithmetic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/arithmetic.py) | Exact integer and rational carriers for M108. Names: InternalInt, InternalRat |
| [free.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/free.py) | Free monoid, module, and ring constructions for M108. Names: Word, FreeMonoid, LinearCombination, FreeModule, FreeRingElement, FreeRing |
| [quotients.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/quotients.py) | Homomorphisms, congruences, and quotient factorization for M108. Names: Homomorphism, CongruenceRelation, EquivalenceClass, QuotientAlgebra, quotient_factorization, verify_quotient_factorization_uniqueness |
| [structures.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/structures.py) | Signatures, terms, and the generic Algebra carrier for M108. Names: Signature, Term, Var, Op, Equation, Algebra |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/InternalAlgebra.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/lean/InternalAlgebra.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/lean/Inventory.lean)

## Test source map

- [tests/test_algebra.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/tests/test_algebra.py): 21 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/SOURCE_MANIFEST.json)
- [algebra.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/algebra.py)
- [arithmetic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/arithmetic.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/evidence/receipt.json)
- [free.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/free.py)
- [lean/InternalAlgebra.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/lean/InternalAlgebra.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/pyproject.toml)
- [quotients.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/quotients.py)
- [structures.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/structures.py)
- [tests/test_algebra.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/tests/test_algebra.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/m108_internal_algebra/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
