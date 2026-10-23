# Research reference: x301_formal_semantics

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 14 / 2 |
| Test files / statically named test definitions | 4 / 47 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/x301_formal_semantics/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/README.md):

> Target X301 formalizes and implements an internal operational semantics where empirical reference
> is grounded in executable counterfactual state perturbations rather than multi-observer committee consensus.
> It embodies the foundational architectural principle: **"Panel agreement is not truth."**
>
> When a panel of independent observers evaluating partial or coarse projections unanimously certifies an
> assertion that is refuted by ground carrier reality or counterfactual intervention, the **Grounding Firewall**
> overrides committee consensus, emits an immutable, byte-pinned `PanelIllusionReceipt` (SHA-256), and triggers
> a typed refusal `StepResult.refusal`, preserving the carrier state strictly unmutated.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/verify.py) | Verification and governance harness for Target X301: Formal Semantics, Empirical Reference & Intervention Grounding. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/verify_sources.py) | Source verification for research/x301_formal_semantics. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/CLAIMS.md): Claims Ledger: Target X301 (Formal Semantics, Empirical Reference & Intervention Grounding); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/README.md): Target X301: Formal Semantics, Empirical Reference & Intervention Grounding; Overview; Architecture; Key Components; Usage Example

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [formulas.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/formulas.py) | Operational formula AST for Target X301. Names: Formula, Atom, Identity, Conj, Disj, Imp, Neg, BoundedForall, BoundedExists, atom, eq, conj, disj, imp, neg, forall, exists |
| [intervention.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/intervention.py) | Executable interventions and empirical-reference checks. Names: Intervention, add_instance_intervention, remove_instance_intervention, toggle_rule_intervention, add_requirement_intervention, has_empirical_reference, find_discriminating_witness, are_behaviorally_congruent |
| [isomorphism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/isomorphism.py) | Signature transport and Challenge-3 canonical isomorphisms. Names: Isomorphism, pushforward, rename_formula, rename_assignment, check_transport_invariance, check_isomorphism, get_challenge3_l_classes, get_challenge3_f_classes |
| [model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/model.py) | Relational carrier model and compositional evaluation. Names: RelationalModel, evaluate |
| [panel.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/panel.py) | Multi-observer panel, SHA-256 receipts, and grounding firewall. Names: Observer, Panel, PanelIllusionReceipt, StepRefusalData, StepResult, GroundingFirewall, evaluate_with_grounding_firewall |
| [semantics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/semantics.py) | Target X301: Formal Semantics, Empirical Reference & Intervention Grounding. |
| [valuation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/valuation.py) | Exact rational Heyting valuations in [0, 1] cap Q. Names: RationalValuation, meet, join, implies, pseudo_complement |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/FormalSemantics.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/lean/FormalSemantics.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/lean/Inventory.lean)

## Test source map

- [tests/test_grounding.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_grounding.py): 11 statically named test definitions.
- [tests/test_isomorphism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_isomorphism.py): 14 statically named test definitions.
- [tests/test_panel_firewall.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_panel_firewall.py): 6 statically named test definitions.
- [tests/test_satisfaction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_satisfaction.py): 16 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/evidence/receipt.json)
- [formulas.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/formulas.py)
- [intervention.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/intervention.py)
- [isomorphism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/isomorphism.py)
- [lean/FormalSemantics.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/lean/FormalSemantics.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/lean/lean-toolchain)
- [model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/model.py)
- [panel.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/panel.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/pyproject.toml)
- [semantics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/semantics.py)
- [tests/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/__init__.py)
- [tests/test_grounding.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_grounding.py)
- [tests/test_isomorphism.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_isomorphism.py)
- [tests/test_panel_firewall.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_panel_firewall.py)
- [tests/test_satisfaction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/tests/test_satisfaction.py)
- [valuation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/valuation.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x301_formal_semantics/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
