# Research reference: g001_target_charter

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 20 |
| Python / Lean source files | 8 / 4 |
| Test files / statically named test definitions | 2 / 16 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/g001_target_charter/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/README.md):

> The G001 package establishes a pre-registered, independent target-class charter
> specifying what constitutes adequacy for candidate Theory of Everything (TOE)
> formal systems before candidate evaluation begins.
>
> This package defines 9 independent adequacy criteria, their 4-way dimension
> partition, an evaluation engine that evaluates candidate systems without retrospective
> target shifting, and functorial comparison morphisms with identity and associative
> composition laws.
>
> The 9 independent criteria are pre-registered and frozen under status
> `TOE_TARGET_CLASS_FROZEN` prior to candidate evaluation:
>
> 1. **Computational capacity criteria**: discrete state transition simulation, fuel and step accounting, and termination or progress detection.
> 2. **Reasoning adequacy**: explicit deduction tracking with separation between operational refusal and logical falsehood.
> 3. **Representational and operational completeness**: operations driven by stored carrier representations without unencoded host function calls or silent scheduler selection.
> 4. **Mathematical foundation recovery**: constructive recovery of discrete mathematical structures without non-constructive shortcuts.
> 5. **Physical adequacy**: embedded observer boundaries, causal locality across independent loci, and monotone resource accounting.
> 6. **Empirical adequacy**: finite observational resolution, rational frequency readouts, and quantitative error bounds.
> 7. **Calculus uniqueness**: presentation invariance under representation isomorphism and minimal primitive bases.
> 8. **Physical-model uniqueness**: prospective discriminating experiments breaking observational bisimulation between rival models.
> 9. **Comparison morphisms**: functorial comparison morphisms between target systems preserving adequacy structures with bounded distortion metrics.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/verify.py) | Verification script for G001 TOE Target-Class Charter. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/verify_sources.py) | Source verification for research/g001_target_charter. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/CLAIMS.md): Claims Ledger — G001 TOE Target-Class Charter; Summary Assessment; Detailed Claims Inventory
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/README.md): G001: TOE Target-Class Charter; Overview; Nine Frozen Adequacy Criteria; Categorical Comparison Morphisms; Constructive Formalization & Axiom Boundary

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [adequacy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/adequacy.py) | Evaluation engine for candidate target systems against the 9 pre-registered criteria. Names: Verdict, CriterionResult, TargetSystem, EvaluationReport, AdequacyEngine |
| [charter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/charter.py) | Target-Class Charter (G001) for Theory of Everything (TOE) candidate systems. Names: CharterFreezeError, CriterionID, AdequacyCriterion, default_criteria, TargetClassCharter |
| [morphism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/morphism.py) | Comparison morphisms connecting distinct candidate target systems. Names: MorphismCompositionError, ComparisonMorphism, identity_morphism, compose_morphisms, verify_category_laws, transfer_adequacy |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Adequacy.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Adequacy.lean)
- [lean/Charter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Charter.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Inventory.lean)
- [lean/Morphism.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Morphism.lean)

## Test source map

- [tests/test_charter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/tests/test_charter.py): 10 statically named test definitions.
- [tests/test_morphisms.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/tests/test_morphisms.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/SOURCE_MANIFEST.json)
- [adequacy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/adequacy.py)
- [charter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/charter.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/evidence/receipt.json)
- [lean/Adequacy.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Adequacy.lean)
- [lean/Charter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Charter.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Inventory.lean)
- [lean/Morphism.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/Morphism.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/lean/lean-toolchain)
- [morphism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/morphism.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/pyproject.toml)
- [tests/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/tests/__init__.py)
- [tests/test_charter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/tests/test_charter.py)
- [tests/test_morphisms.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/tests/test_morphisms.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g001_target_charter/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
