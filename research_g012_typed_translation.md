# Research reference: g012_typed_translation

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 11 / 6 |
| Test files / statically named test definitions | 5 / 25 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/g012_typed_translation/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/README.md):

> This research tree implements and formalizes the general multi-sorted relational signature translation framework, establishing a constructive boundary codec between multi-sorted structures and a five-partition relational carrier:
>
> $$\text{Carrier} = (\text{data}, \text{forms}, \text{insts}, \text{rules}, \text{reqs})$$
>
> Scope correction (2026-09-23): these names resemble the sealed admission
> regime. Python uses sorted string tokens and permits removals of instances,
> rules, and requirements; sealed admission is monotone. Lean instead packages
> typed structures in inductive tokens and proves its own decode-after-encode
> identity and step commutation. These theorems do not verify the Python parser
> or an inverse on every relational state. Neither implementation establishes
> a native-regime isomorphism or a commuting square with sealed admission events.
>
> The module supplies:
>
> - **`signature.py`**: Finite multi-sorted signatures supporting sorts, constants, relation symbols of arbitrary arities, and function symbols, paired with canonical `TypedStructure` carriers and operational transitions `step(S, op)`.
> - **`codec.py`**: Constructive bidirectional encoder `encode` and decoder `decode` returning structured `Result[TypedStructure, Refusal]`.
> - **`naturality.py`**: Signature morphisms $\sigma: \Sigma_1 \to \Sigma_2$, translation functoriality, naturality square commutation, and exact rational distortion vectors in $\mathbb{Q}^3$ (`fractions.Fraction`).
> - **`specialization.py`**: Bounded specialization recovering the exact historical 1,459-history prefix census from `research/typed_translation/`.
> - **`lean/`**: Constructive Lean 4 package with an enumerated theorem census and strict axiom boundary contained within `{'propext', 'Quot.sound'}` (zero `Classical.choice`, zero mathlib).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/verify.py) | Master Verification Script for G012 Bound-Uniform Typed Translation & General Signature Codec. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/verify_sources.py) | Source verification for research/g012_typed_translation. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/CLAIMS.md): Claims Ledger: G012 Bound-Uniform Typed Translation & General Signature Codec; Claims Summary Table; Detailed Claim Specifications; CL-G012-01: Signature & Structure Canonicality; CL-G012-02: Round-Trip Codec Invertibility
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/README.md): G012 Bound-Uniform Typed Translation & General Signature Codec; 1. Architectural Overview; 2. Boundary Codec & Structured Refusals; 2.1 Relational Grammar; 2.2 Invertibility and Refusal Preservation

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [codec.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/codec.py) | Constructive encoder and decoder between typed structures and relational grammar. Names: RefusalCode, Refusal, Ok, Err, RelationalState, RelationalOp, step_relational, encode, decode, encode_op, step_commutation_holds |
| [naturality.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/naturality.py) | Signature renamings, functoriality, naturality, and rational distortion vectors. Names: Renaming, renaming_naturality_commutes, DistortionVector, compute_distortion |
| [signature.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/signature.py) | Typed finite structure signatures and structures. Names: ConstantSymbol, RelationSymbol, FunctionSymbol, ObserverSymbol, Signature, TypedStructure, StructureOp, AddElement, SetConstant, AddRelationTuple, SetFunctionValue, step |
| [specialization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/specialization.py) | Bounded specialization recovering the historical 1,459-history prefix census. Names: HistoricalEvent, SpecializedReplay, initial_replay, accepts, step_replay, canonical_history_order, enumerate_specialized_histories, replay_history, verify_specialization_recovery |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Codec.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Codec.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Inventory.lean)
- [lean/NativeAdmission.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/NativeAdmission.lean)
- [lean/Naturality.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Naturality.lean)
- [lean/Signature.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Signature.lean)
- [lean/Specialization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Specialization.lean)

## Test source map

- [tests/test_axiom_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_axiom_reports.py): 1 statically named test definitions.
- [tests/test_codec.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_codec.py): 10 statically named test definitions.
- [tests/test_commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_commutation.py): 6 statically named test definitions.
- [tests/test_naturality.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_naturality.py): 5 statically named test definitions.
- [tests/test_specialization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_specialization.py): 3 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/SOURCE_MANIFEST.json)
- [codec.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/codec.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/evidence/receipt.json)
- [lean/Codec.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Codec.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Inventory.lean)
- [lean/NativeAdmission.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/NativeAdmission.lean)
- [lean/Naturality.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Naturality.lean)
- [lean/Signature.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Signature.lean)
- [lean/Specialization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/Specialization.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/lean/lean-toolchain)
- [naturality.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/naturality.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/pyproject.toml)
- [signature.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/signature.py)
- [specialization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/specialization.py)
- [tests/test_axiom_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_axiom_reports.py)
- [tests/test_codec.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_codec.py)
- [tests/test_commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_commutation.py)
- [tests/test_naturality.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_naturality.py)
- [tests/test_specialization.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/tests/test_specialization.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g012_typed_translation/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
