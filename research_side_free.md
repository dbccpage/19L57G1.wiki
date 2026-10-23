# Research reference: side_free

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 52 |
| Python / Lean source files | 25 / 3 |
| Test files / statically named test definitions | 11 / 364 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/side_free/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/STATUS.md):

> One rung, one requirement, two carriers, one enumerator.  What follows is
> what the machine returned, scored against predictions frozen before any code
> of this tree existed.
>
> 1. `DESIGN.md` and `PREDICTIONS.md` were committed **alone**, before any code
>    existed, in the commit whose message is
>    *side_free: freeze the design and predictions before any code*.
>    * `DESIGN.md` sha256
>      `7cd9d5487614e6b542a53371f10f19a1daa2ace7447c5132695b6f1ce4a0880e`
>    * `PREDICTIONS.md` sha256
>      `24d6bdf5a6a7be653f1dd49d316457e92c43bfe58cebd2cc7a96149e1f517049`
> 2. Both digests are pinned in `verify_pins.py`, which checks them in the
>    working tree, the index, `HEAD`, and every commit that touched the path.
>    Neither file has been edited since.
> 3. Everything else — the kernel, the mirror, the enumerator, the gates, the
>    Lean package, the receipt — arrived in the build commit that followed.
>
> All six gates passed; the record is not VOID.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/check_coverage.py) | The side-free control tree's own dual 95% gate. |
| [run_comparison.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/run_comparison.py) | Write the price-list comparison: the receipt and the document it renders. |
| [run_side_free.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/run_side_free.py) | Write the side-free control's receipt. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/verify_lean.py) | Build the tree's Lean package from clean, scan every .lean file for the forbidden tokens as text, require every module under lean/SideFree/ to lie in the root's transitive import closure (a module the root does not reach is text-scanned but never elaborated, so a type error or a disallowed axiom in it would go unseen), require every theorem declared under le |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/verify_pins.py) | Pins of the side-free control. |

## Reports, assumptions, claims, and operating notes

* [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/CLAIM_LEDGER.md): Claim ledger: the side-free control; SF-CARRIER-NOTHING-ADMITTED; SF-SUPPLY-INERT; SF-ADMISSION-ONLY; SF-REQUIREMENT-INHERITED
* [COMPARISON.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/COMPARISON.md): The price list: the pinned world beside the side-free control; Gates; The rows; genesis; one admitted mark
* [DELETED.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/DELETED.md): The deletion register; How the population is fixed; How the classification is fixed, and how it is held; What is scanned, and what is not; The removed refusal
* [DESIGN.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/DESIGN.md): The side-free control: design; 0. What this tree is a control for, and what it is not; 1. Classification ledger; 2. The pin; 3. The carrier
* [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/MANUAL.md): Operating manual: the side-free control; Commands, from the repository root; What this tree adds, gate by gate; Proving a gate: the injection record; What the gates are worth, stated exactly
* [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/PREDICTIONS.md): Frozen predictions; The four the caller named; The row vector; Plurality, routes, and the second measure; The censuses
* [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/STATUS.md): Status: the side-free control; The order of the work, which is the evidence; The answer; The terminal sentence, and its scope; The frozen predictions, scored
* [change_log.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/change_log.md): Change log: the side-free control; 2026-09-05 — repair pass on the review findings; 2026-09-05 — second repair pass: what the first pass left behind; 2026-09-05 — third repair pass: the registered step, and a mislabelled count; 2026-09-05 — fourth repair pass: five carried findings

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [code/sidefree/candidates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/candidates.py) | The declared candidate space of the side-free world, and its carrier view. Names: transfers, Augmentation, candidate_space, changed_coordinates, capabilities, point_name, mark_permutations_permitted, flags, effective_structure, caller_history, shared_policy_history, process_admission, candidate_history, relabelled, caller_wholes, comparison_regimes, admitted, has_index_0, has_index_1, carries_label_a, property_domain, domain_images, property_invariant, property_separates, collateral_facts, event_json, probes, route_census_regimes, withdrawal_census, SideFreeCarrier |
| [code/sidefree/control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/control.py) | The decisive computation: six gates, two carriers, one decided record. Names: carries_a_deleted_stem, side_free_identifiers, pin_bytes, pin_data, pin_meta, as_list, as_dict, dig, pin_reading, pin_rows, pin_verdict_rows, gate_pin_bytes, commit_check, gate_requirement_texts, gate_capability_texts, gate_verdict_replay, gate_forgetful_lemma, gate_mirror_matches_the_pin, control_rows, mirror_rows, joined_routes, route_table, generators, forms_with_a_holding_instance, control_judgment_forms, mirror_judgment_forms, control_judgments_at_genesis, mirror_judgments_at_genesis, mirror_coordinates_fixed_at_genesis, endowment_ledger, census_block, refusal_message, identity_policies, caller_histories, mu2_restricted_from_pin, mu2_block, deletion_register_block, verdict_value, decided_object, exclude_for_mirror, secondary_block, key_choice_block, admitted_separates, observation_grammar_block, summarize, withdrawal_port, Clause, Prediction, frozen_text, ledger_declared_cells, ledger_cells_read, score_predictions, terminal_block, decide, render |
| [code/sidefree/enumerate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/enumerate.py) | The generic enumerator: one code path over two carriers. Names: key_json, Carrier, permutations_of, newly_available, row, enumerate_rows, eligible, minima, named, everywhere_satisfying |
| [code/sidefree/mirror.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/mirror.py) | The mirror: this tree's own re-declaration of a side-typed carrier. Names: MirrorError, OpaqueDatum, Regime, genesis, Supply, AdmitMark, AdmitOccurrence, step, replay, certify, event_follows, Whole, read_whole, admitted_side, caller_wholes, OnSide, SideNamed, observation_holds, mark_observations, reflect, rename_marks, serialize, serialize_keeping_labels, key_of, permitted_images_under, automorphisms_under, marks_separable_under, side_exchanging_automorphism_under, is_isomorphic_under, canonical_under, mark_orbit_under, no_permitted_renaming_moves_an_index, Augmentation, candidate_space, changed_coordinates, point_name, reflection_permitted, mark_permutations_permitted, names_admitted, flags, effective_structure, caller_history, process_admission, candidate_history, relabelled, comparison_regimes, collateral_facts, on_side_0, on_side_1, has_index_0, has_index_1, carries_label_a, property_domain, domain_images, property_invariant, property_separates, forget, side_free_permutations, lemma_cells, forgetful_lemma, withdrawal_census, route_census_regimes, event_json, probes, MirrorCarrier |
| [code/sidefree/model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/model.py) | The side-free carrier: regimes, events, replay, observation, renaming. Names: AdmissionError, OpaqueDatum, Regime, genesis, Supply, AdmitMark, AdmitOccurrence, step, replay, certify, event_follows, mentioned, supplied, Admitted, observation_holds, mark_observations, observations, mark_profile, new_observations, rename_marks, serialize, serialize_keeping_labels, key_of, permitted_images_under, automorphisms_under, mark_automorphism_to_under, marks_separable_under, is_isomorphic_under, canonical_under, mark_orbit_under, no_permitted_renaming_moves_an_index |
| [code/sidefree/presentation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/presentation.py) | The presentation layer: reading a supplied whole. Names: PresentationError, Whole, read_whole, supply_event, admission_event |
| [code/sidefree/requirement.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/requirement.py) | The imposed requirement, its second reading, and the one shared verdict. Names: separates |
| [comparison.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/comparison.py) | The price list: the pinned world beside the side-free control. Names: manifest, pin_meta, as_dict, as_list, dig, vendored_receipts, git_bytes, Load, load_pinned, side_free_record, Pin, Receipt, Computed, Declared, Count, Collapsed, NoStatement, Cell, Resolver, comparable, difference, retained_regime, one_mark_regime, available_admissions, control_computed, order_probe, policy_probe, names_a_side, mirror_reads_the_placement, control_reads_the_placement, minima_reading_a_side, classify_dependence, dependence_block, Price, Spec, specs, extra_computed, price_cells, status_of, pinned_field_is_declared_not_computed, record_field_is_declared_not_computed, reads_a_pinned_path, boundary_source_census, build_row, bought_table, gate_declared_values, gate_receipt_agrees, gate_minimum_join, gate_taxonomy, gate_bytes, verdict_block, compare, render, declare_values, show, sentence, difference_text, document |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

* [lean/SideFree.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/SideFree.lean)
* [lean/SideFree/Basic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/SideFree/Basic.lean)
* [lean/SideFree/Forget.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/SideFree/Forget.lean)

## Test source map

* [tests/test_comparison.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_comparison.py): 91 statically named test definitions.
* [tests/test_control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_control.py): 50 statically named test definitions.
* [tests/test_deletion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_deletion.py): 13 statically named test definitions.
* [tests/test_isolation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_isolation.py): 9 statically named test definitions.
* [tests/test_mirror.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_mirror.py): 26 statically named test definitions.
* [tests/test_model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_model.py): 32 statically named test definitions.
* [tests/test_negatives.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_negatives.py): 44 statically named test definitions.
* [tests/test_predictions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_predictions.py): 36 statically named test definitions.
* [tests/test_prose_numbers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_prose_numbers.py): 17 statically named test definitions.
* [tests/test_registration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_registration.py): 5 statically named test definitions.
* [tests/test_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_space.py): 41 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

* [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/.gitattributes)
* [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/.gitignore)
* [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/CLAIM_LEDGER.md)
* [COMPARISON.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/COMPARISON.md)
* [DELETED.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/DELETED.md)
* [DESIGN.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/DESIGN.md)
* [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/MANUAL.md)
* [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/PREDICTIONS.md)
* [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/SOURCE_MANIFEST.json)
* [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/STATUS.md)
* [change_log.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/change_log.md)
* [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/check_coverage.py)
* [code/sidefree/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/__init__.py)
* [code/sidefree/candidates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/candidates.py)
* [code/sidefree/control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/control.py)
* [code/sidefree/enumerate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/enumerate.py)
* [code/sidefree/mirror.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/mirror.py)
* [code/sidefree/model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/model.py)
* [code/sidefree/presentation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/presentation.py)
* [code/sidefree/requirement.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/code/sidefree/requirement.py)
* [comparison.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/comparison.py)
* [lean/SideFree.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/SideFree.lean)
* [lean/SideFree/Basic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/SideFree/Basic.lean)
* [lean/SideFree/Forget.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/SideFree/Forget.lean)
* [lean/axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/axioms.txt)
* [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/lake-manifest.json)
* [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/lakefile.toml)
* [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/lean/lean-toolchain)
* [pinned/BOUNDARY_PIN.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/pinned/BOUNDARY_PIN.json)
* [pinned/QUOTATIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/pinned/QUOTATIONS.md)
* [pinned/boundary_challenge0.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/pinned/boundary_challenge0.json)
* [pinned/boundary_challenge1.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/pinned/boundary_challenge1.json)
* [pinned/boundary_challenge2.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/pinned/boundary_challenge2.json)
* [pinned/boundary_challenge3.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/pinned/boundary_challenge3.json)
* [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/pyproject.toml)
* [receipts/comparison.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/receipts/comparison.json)
* [receipts/side_free.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/receipts/side_free.json)
* [run_comparison.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/run_comparison.py)
* [run_side_free.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/run_side_free.py)
* [tests/test_comparison.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_comparison.py)
* [tests/test_control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_control.py)
* [tests/test_deletion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_deletion.py)
* [tests/test_isolation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_isolation.py)
* [tests/test_mirror.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_mirror.py)
* [tests/test_model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_model.py)
* [tests/test_negatives.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_negatives.py)
* [tests/test_predictions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_predictions.py)
* [tests/test_prose_numbers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_prose_numbers.py)
* [tests/test_registration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_registration.py)
* [tests/test_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/tests/test_space.py)
* [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/verify_lean.py)
* [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/side_free/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
