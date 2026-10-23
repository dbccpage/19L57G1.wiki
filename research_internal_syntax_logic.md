# Research reference: internal_syntax_logic

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 18 |
| Python / Lean source files | 7 / 5 |
| Test files / statically named test definitions | 1 / 20 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/internal_syntax_logic/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/README.md):

> This research package implements and formalizes Requirement R3 (**M100–M103: Internal Syntax, Operational Logic, Resource Pricing & Universal Connectives**) within the Genesis research program. The package provides a fully constructive, self-contained development in Lean 4 (without `mathlib`, `#print axioms` strictly contained in `{"propext", "Quot.sound"}`) paired with executable Python mirrors and comprehensive test suites.
>
> ---
>
> ---
>
> Following the Claim Hygiene Rule:
>
> 1. **What these artifacts support:**
>    - Supports constructive capture-free substitution over internalized syntax without ambient host name supplies or external freshness oracles.
>    - Supports cut reduction, operational soundness, and consistency ($\neg [] \vdash \bot$) in a substructural linear logic where resource contexts are explicitly accounted.
>    - Supports tracking provenance addresses and cost bounds across structural exchange, weakening, and copy-safe contraction.
>    - Supports categorical product, coproduct, and internal hom universal properties by unique morphism factoring.
>    - Supports the operational separation where a refusal event preserves state without mutation and does not fabricate a proof of constructive absurdity.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/verify.py) | Master Verification Script for M100–M103 Internal Syntax, Operational Logic & Connectives. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/verify_sources.py) | Source verification for research/internal_syntax_logic. |

## Reports, assumptions, claims, and operating notes

- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/README.md): M100–M103: Internal Syntax, Operational Logic & Connectives; Overview; Package Architecture; 1. Python Implementation & Test Suite; 2. Lean 4 Constructive Package

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [connectives.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/connectives.py) | M103: Connectives by Universal Property & Refusal Separation. Names: MorId, MorComp, MorFst, MorSnd, MorPair, MorInl, MorInr, MorCopair, MorTensor, MorEval, MorCurry, simplify_morphism, RefusalReason, StepSuccess, StepRefusal, StepHalted, neg, step_with_state_preservation |
| [logic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/logic.py) | M101: Resource-Sensitive Consequence & Operational Logic. Names: Atom, One, Tensor, Lolli, WithF, PlusF, Bang, Bot, formula_size, eval_formula, eval_context, Derivation, d_id, d_one_r, d_one_l, d_tensor_r, d_tensor_l, d_lolli_r, d_lolli_l, d_cut, reduce_tensor_cut, reduce_lolli_cut |
| [pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/pricing.py) | M102: Resource Pricing & Structural Rules. Names: RootAddress, ChildAddress, address_origin, address_depth, TaggedFormula, duplicate_bang, CostModel, PricedDerivation, priced_id, priced_exchange, priced_weakening, priced_contraction |
| [syntax.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/syntax.py) | M100: Internal Syntax, Renaming Functoriality & Capture-Free Substitution. Names: Var, Lam, App, Const, term_size, lift_renaming, rename, lift_subst, subst, subst_single, id_renaming, id_subst |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Connectives.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Connectives.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Inventory.lean)
- [lean/Logic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Logic.lean)
- [lean/Pricing.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Pricing.lean)
- [lean/Syntax.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Syntax.lean)

## Test source map

- [tests/test_logic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/tests/test_logic.py): 20 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/SOURCE_MANIFEST.json)
- [connectives.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/connectives.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/evidence/receipt.json)
- [lean/Connectives.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Connectives.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Inventory.lean)
- [lean/Logic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Logic.lean)
- [lean/Pricing.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Pricing.lean)
- [lean/Syntax.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/Syntax.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/lean/lean-toolchain)
- [logic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/logic.py)
- [pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/pricing.py)
- [syntax.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/syntax.py)
- [tests/test_logic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/tests/test_logic.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/internal_syntax_logic/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
