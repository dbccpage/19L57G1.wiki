# Research reference: boundary_seed

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 88 |
| Python / Lean source files | 39 / 9 |
| Test files / statically named test definitions | 15 / 566 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/boundary_seed/paper.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/paper.md):

> `AuthorityEffect: None`.  A source-isolated derivation from the inscription
> `<|>`, carried out inside this repository under the read-only seed
> `research/boundary_seed/SEED.md`.  The instrument had already reviewed the
> sealed derivation and declared that remembered structure influenced this
> run.  It is therefore **not evidence of blind or independent discovery**.
> This paper grows one challenge, and then one continuation stage, per
> session; sections not reached say so.
>
> The seed is read-only, sha256
> `ba30bcd600d8232f054f3b4d9a5d03caafaa7442dfd8095643f39cfcea1ad0be`.
> The run writes only `research/boundary_seed/` and the append-only
> registration of its checks in the research job of the workflow.  Until a
> validated, dedicated `FREEZE.md` commit exists, the declared procedure reads nothing of the repository
> beyond the seed, five named contract sections, and its own tree; it imports
> nothing from the sealed kernel and builds its own.  The source-isolation
> scan checks working, index, and committed-history bytes for citations into
> the named sealed paths, sealed claim and Lean identifiers, sealed-kernel
> imports, and identifiable other research-tree names.  This mechanical
> scan cannot establish what the instrument remembered or read elsewhere.
>
> The instrument drafted the seed in the same session after reviewing the
> sealed derivation and research trees.  `MANUAL.md` and the Challenge 0
> status record its use of remembered kernel shape, a designation convention,
> and the expected observation choice.  Commit history proves only that the
> seed, plan/manual, and predictions were committed in that order before the
> branch committed code or proofs; it cannot prove when untracked or off-tree
> work was written.  The surviving provenance claim is therefore
> `SOURCE_ISOLATED_WITH_DECLARED_PRIOR_EXPOSURE`, not “blind derivation.”
> Challenges 1 to 5 were each closed in a fresh session under the same
> ceiling, and continuation stage 1 in a session after them; each status records
> where a remembered shape was used, and the stage-1 predictions name, in the
> frozen file itself, the four numbers their writer had already computed before
> freezing them.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/check_coverage.py) | The tree's own dual 95% gate. |
| [run_challenge0.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge0.py) | Write the Challenge 0 receipt.  Deterministic: sorted keys, LF, no timestamp, no environment value. |
| [run_challenge1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge1.py) | Write the Challenge 1 receipt.  Deterministic: sorted keys, LF, no timestamp, no environment value. |
| [run_challenge2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge2.py) | Write the Challenge 2 receipt.  Deterministic: sorted keys, LF, no timestamp, no environment value. |
| [run_challenge3.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge3.py) | Write the Challenge 3 receipt.  Deterministic: sorted keys, LF, no timestamp, no environment value. |
| [run_challenge4.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge4.py) | Write the Challenge 4 receipt.  Deterministic: sorted keys, LF, no timestamp, no environment value. |
| [run_challenge5.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge5.py) | Write the Challenge 5 receipt.  Deterministic: sorted keys, LF, no timestamp, no environment value. |
| [run_continuation1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_continuation1.py) | Write the continuation stage 1 receipt.  Deterministic: sorted keys, LF, no timestamp, no environment value. |
| [run_continuation2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_continuation2.py) | Write the deterministic stage-2 receipt, with explicit replay available. |
| [verify_freeze.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_freeze.py) | Validate the one-time source freeze, not its mathematical stopping claims. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_lean.py) | Build the tree's Lean package from clean, scan every .lean file for the forbidden tokens as text, require every module under lean/BoundarySeed/ to lie in the root's transitive import closure (a module the root does not reach is text-scanned but never elaborated, so a type error or a disallowed axiom in it would go unseen), require every theorem declared unde |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_pins.py) | Pins of the boundary derivation. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_sources.py) | Source verification for research/boundary_seed. |

## Reports, assumptions, claims, and operating notes

- [FREEZE.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/FREEZE.md): Source freeze
- [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/MANUAL.md): MANUAL: operating the boundary derivation; Declared readings, recorded before the first challenge; Commands; Source freeze protocol: metatheoretic custody only; Session protocol
- [PLAN.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/PLAN.md): PLAN: the boundary derivation; Write-root boundary; Execution plan; Assumption discipline; Proof gates
- [SEED.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/SEED.md): BOUNDARY SEED — a second blind derivation, from '<\|>'; 0. Isolation, and the one thing this run is blind to; 1. Initial inscription; 2. Research question; 3. Mandatory blind challenge sequence
- [change_log.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/change_log.md): Change log: the boundary derivation; 2026-09-04, seed commit; 2026-09-04, plan and manual; 2026-09-04, Challenge 0 predictions frozen; 2026-09-04, Challenge 0
- [claim_ledger.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/claim_ledger.md): Claim ledger: the boundary derivation; B-BOUNDARY; B-DATUM; B-PROVENANCE; B0-COLLAPSE-U
- [comparison.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/comparison.md): Post-freeze comparison; Objects and evidence boundary; Every result of the boundary run; First-derivation and research terminal inventory; Sealed terminal statement
- [paper.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/paper.md): The boundary derivation: Challenges 0 to 5 and continuation stages 1 and 2, under declared prior exposure; 0. Experimental and provenance boundary; 1. Metatheory and object language; 2. The admitted boundary: one declaration, two readings; 3. Definitions, in dependency order

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [code/boundary/challenge0.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge0.py) | Challenge 0: the initial state ''<\|>'' under readings U and O, with no object-language operation. Names: profile_json, annotation_contains_event, state_event_generators, observation_vocabulary, judgment_json, reflection_census, genesis_facts, score, build |
| [code/boundary/challenge1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge1.py) | Challenge 1: the supply of ''<a\|>'' under readings U and O. Names: event_json, history_json, judgments_json, key_json, judgment_domain, regime_domain, invariant_under_permitted_renamings, separating_judgments, probes, refusal, one_step_admissions, event_returning_functions_by_module, supply_facts, current_state_facts, retention_facts, candidate_facts, convention_facts, candidate_classes, reading_facts, score_c0x, score, tally, build |
| [code/boundary/challenge2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge2.py) | Challenge 2: the caller supplies and retains ''<a\|>'' and ''<\|a>''. Names: event_json, history_json, policy_event, caller_history, refusal, policy_facts, identity_policy_facts, later_event_facts, regime_domain, mark_form_invariant, separating_mark_forms, different_sides_census, witness_json, automorphism_facts, separation_facts, order_facts, label_facts, convention_facts, price_facts, retained_facts, reading_facts, score_c1x, score, tally, event_returning_functions_by_module, build |
| [code/boundary/challenge3.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge3.py) | Challenge 3: the caller requires '<a\|>' and '<\|a>' to be internally separable in a precisely declared sense. Names: on_side_0, on_side_1, has_index_0, has_index_1, carries_label_a, Augmentation, candidate_space, changed_coordinates, capabilities, mu1, is_one_step, bundles, point_name, reflection_permitted, mark_permutations_permitted, names_admitted, flags, key_of, effective_structure, probes, process_admission, candidate_history, relabelled, comparison_regimes, requirement_met, orbit_property_separates, property_domain, domain_images, property_invariant, property_separates, mark_property_facts, collateral_facts, mu2, sides_fact_agrees_with_the_requirement, point_row, class_key, expected_placement, one_step_detail, counterfactual_square, price_facts, minima, one_step_minima, reading_facts, process_admission_facts, named, score_c2x, score, tally, event_returning_functions_by_module, build |
| [code/boundary/challenge4.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge4.py) | Challenge 4: the caller supplies and retains '<a\|b>' and '<b\|a>' and requires their internal separability in the declared sense. Names: set_has_a_mark_on_side_0, set_has_a_mark_on_side_1, set_contains_mark_0, set_carries_label_a_on_side_0, set_is_the_first_whole, Augmentation, candidate_space, changed_coordinates, capabilities, mu1, is_one_step, bundles, point_name, reflection_permitted, names_admitted, renamings, effective_structure, caller_wholes, retention_history, retention_groups, process_admission, candidate_history, configuration_of, relabelled, matching_broken, comparison_configurations, requirement_met, orbit_witness_separates, mark_pairs, separable_mark_pairs, marks_pairwise_separable, property_domain, two_element_sets, domain_images, property_invariant, property_key_determined, property_separates, whole_property_facts, Analysis, analyse, collateral_facts, mu2, holding, fact_agrees_with_the_requirement, witness_json, class_key, point_row, expected_placement, one_step_detail, grouping_square, reader_facts, nested_whole_refusal, price_facts, named, reduction_to_challenge_3, process_admission_facts, reading_facts, score_c3x, score, tally, event_returning_functions_by_module, build |
| [code/boundary/challenge5.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge5.py) | Challenge 5: the caller supplies and retains '<<a\|>\|>', a whole within a side. Names: Point, point_space, changed_coordinates, capabilities, mu1, is_one_step, bundles, point_name, policy_count, policy_is_one_step, named_levels, unnamed_levels, reachable_levels, effective_unnamed_levels, effective_structure, PolicyRefusal, side_items, placements, policy_history, flat_history, Retention, retain, domain_items, domain_wholes, domain, domain_texts, retained_key, domain_behaviour, behaviour_digest, class_key, differing_inscriptions, depths_over_the_domain, signatures_agree, depth_signatures, depth_determined_by_the_key, closed_grammar_forms_reading_depth, collateral_facts, mu2, holding, facts_agreeing_everywhere, deepest_place_a_policy_names, a_place_of_that_depth_is_nameable, further_mark_within_the_inner_whole, deep_event_json, deep_history_json, deep_regime_json, probes, point_row, point_detail, reader_facts, order_facts, price_facts, named, policy_rows, policy_separation, reading_facts, score_c4x, score, tally, event_returning_functions_by_module, outside_facts, build |
| [code/boundary/continuation1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/continuation1.py) | Continuation stage 1: the branches, their challenge generators, and the declared resource bounds. Names: rung_minima, rung_classes, rung_minimum, Branch, augmentation_named, policy_named, branch_candidates, branch_renamings, branch_retention, inherited_history, branch_history, configuration_of_retention, branch_configuration, retention_certified, branch_certified, branch_policy_key, branch_least_key, branch_key, branch_key_without_the_policy, branch_classes, branch_classes_without_the_policy, declared_branches, branch_tags, branch_pairs, remaining_demands, demand_met, live_requirement, domain_texts, presented_indices, first_missing, least_unpresented_index, text_at, least_unpresented, marks_in, domain_member_with_marks, Generator, generator_space, changed_coordinates, capabilities, mu1, is_one_step, bundles, generator_name, effective_structure, emitted_inscription, emitted_demand, emitted, emitted_key, generator_behaviour, behaviour_digest, generator_class_key, differing_branches, branch_substitution_census, nodes, round_bound, branching_bound, bounds_facts, generator_row, branch_detail, reading_facts, record_facts, verdict, combine, event_returning_functions, score, score_c5x, tally, event_returning_functions_by_module, events_named_facts, build |
| [code/boundary/continuation2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/continuation2.py) | One bounded continuation stage, with attempted and accepted rounds separate. Names: State, Challenge, Response, initial, origin_configuration, configuration, full_history, renamings, requirement, requirements, next_challenge, candidates, apply_response, valid, policy_key, state_key, response_rows, initial_lines, challenge_json, state_json, execute, score, build, render, verify_export |
| [code/boundary/model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/model.py) | Admitted regimes, events, replay, observation, and renaming for the boundary world, as far as Challenges 0 to 2 require. Names: AdmissionError, OpaqueDatum, Regime, genesis, Supply, AdmitMark, AdmitOccurrence, step, replay, certify, event_follows, mentioned, supplied, OnSide, SideNamed, observation_holds, contents, side_profile, sides_collapsed, mark_observations, name_observations, observations, mark_profile, new_observations, reflect, rename_marks, serialize, canonical, permitted_images, isomorphism_witness, is_isomorphic, fixed_up_to_mark_renaming, is_automorphism_reflection, automorphisms, mark_automorphism_to, marks_internally_separable, side_exchanging_automorphism, mark_side, marks_on_different_sides, serialize_keeping_labels, permitted_images_under, automorphisms_under, mark_automorphism_to_under, marks_separable_under, side_exchanging_automorphism_under, is_isomorphic_under, canonical_under, mark_orbit_under, Renamings, Configuration, tag_maps, relabel_groups, rename_groups, configuration_key, permitted_configuration_images, configuration_automorphisms, group_carrying_automorphism, wholes_separable_in, mark_carrying_automorphism, marks_separable_in, configurations_isomorphic, whole_orbit, DeepRegime, deep_genesis, AdmitAt, deep_step, deep_replay, deep_certify, deep_event_follows, depth_of, flatten_deep, exchange_level, deep_rename_marks, deep_serialize, level_flip_sets, deep_permitted_images, deep_automorphisms, deep_is_isomorphic, deep_canonical, deep_mark_orbit |
| [code/boundary/presentation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/presentation.py) | The presentation layer: reading a supplied whole, and the convention that maps a presented side to an admitted side. Names: PresentationError, Whole, read_whole, supply_event, admitted_side, admission_event, PairWhole, read_pair_whole, pair_marks, NestedWhole, whole_depth, render_item, render_whole, read_nested_whole |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/BoundarySeed.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed.lean)
- [lean/BoundarySeed/Basic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Basic.lean)
- [lean/BoundarySeed/Challenge1.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge1.lean)
- [lean/BoundarySeed/Challenge2.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge2.lean)
- [lean/BoundarySeed/Challenge3.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge3.lean)
- [lean/BoundarySeed/Challenge4.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge4.lean)
- [lean/BoundarySeed/Challenge5.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge5.lean)
- [lean/BoundarySeed/Continuation1.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Continuation1.lean)
- [lean/BoundarySeed/Continuation2.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Continuation2.lean)

## Test source map

- [tests/test_blind.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_blind.py): 12 statically named test definitions.
- [tests/test_challenge0.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge0.py): 18 statically named test definitions.
- [tests/test_challenge1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge1.py): 42 statically named test definitions.
- [tests/test_challenge2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge2.py): 34 statically named test definitions.
- [tests/test_challenge3.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge3.py): 56 statically named test definitions.
- [tests/test_challenge4.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge4.py): 75 statically named test definitions.
- [tests/test_challenge5.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge5.py): 107 statically named test definitions.
- [tests/test_continuation1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_continuation1.py): 98 statically named test definitions.
- [tests/test_continuation2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_continuation2.py): 37 statically named test definitions.
- [tests/test_coverage_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_coverage_gate.py): 2 statically named test definitions.
- [tests/test_freeze.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_freeze.py): 21 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_lean_gate.py): 4 statically named test definitions.
- [tests/test_model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_model.py): 47 statically named test definitions.
- [tests/test_presentation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_presentation.py): 8 statically named test definitions.
- [tests/test_prose_citations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_prose_citations.py): 5 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/.gitignore)
- [FREEZE.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/FREEZE.md)
- [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/MANUAL.md)
- [PLAN.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/PLAN.md)
- [SEED.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/SEED.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/SOURCE_MANIFEST.json)
- [challenge0/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge0/PREDICTIONS.md)
- [challenge0/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge0/STATUS.md)
- [challenge1/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge1/PREDICTIONS.md)
- [challenge1/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge1/STATUS.md)
- [challenge2/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge2/PREDICTIONS.md)
- [challenge2/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge2/STATUS.md)
- [challenge3/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge3/PREDICTIONS.md)
- [challenge3/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge3/STATUS.md)
- [challenge4/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge4/PREDICTIONS.md)
- [challenge4/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge4/STATUS.md)
- [challenge5/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge5/PREDICTIONS.md)
- [challenge5/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/challenge5/STATUS.md)
- [change_log.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/change_log.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/check_coverage.py)
- [claim_ledger.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/claim_ledger.md)
- [code/boundary/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/__init__.py)
- [code/boundary/challenge0.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge0.py)
- [code/boundary/challenge1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge1.py)
- [code/boundary/challenge2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge2.py)
- [code/boundary/challenge3.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge3.py)
- [code/boundary/challenge4.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge4.py)
- [code/boundary/challenge5.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/challenge5.py)
- [code/boundary/continuation1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/continuation1.py)
- [code/boundary/continuation2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/continuation2.py)
- [code/boundary/model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/model.py)
- [code/boundary/presentation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/code/boundary/presentation.py)
- [comparison.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/comparison.md)
- [continuation/stage1/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/continuation/stage1/PREDICTIONS.md)
- [continuation/stage1/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/continuation/stage1/STATUS.md)
- [continuation/stage2/PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/continuation/stage2/PREDICTIONS.md)
- [continuation/stage2/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/continuation/stage2/STATUS.md)
- [lean/BoundarySeed.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed.lean)
- [lean/BoundarySeed/Basic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Basic.lean)
- [lean/BoundarySeed/Challenge1.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge1.lean)
- [lean/BoundarySeed/Challenge2.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge2.lean)
- [lean/BoundarySeed/Challenge3.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge3.lean)
- [lean/BoundarySeed/Challenge4.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge4.lean)
- [lean/BoundarySeed/Challenge5.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Challenge5.lean)
- [lean/BoundarySeed/Continuation1.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Continuation1.lean)
- [lean/BoundarySeed/Continuation2.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/BoundarySeed/Continuation2.lean)
- [lean/axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/axioms.txt)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/lean/lean-toolchain)
- [paper.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/paper.md)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/pyproject.toml)
- [receipts/challenge0.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/challenge0.json)
- [receipts/challenge1.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/challenge1.json)
- [receipts/challenge2.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/challenge2.json)
- [receipts/challenge3.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/challenge3.json)
- [receipts/challenge4.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/challenge4.json)
- [receipts/challenge5.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/challenge5.json)
- [receipts/continuation1.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/continuation1.json)
- [receipts/continuation2.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/receipts/continuation2.json)
- [run_challenge0.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge0.py)
- [run_challenge1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge1.py)
- [run_challenge2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge2.py)
- [run_challenge3.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge3.py)
- [run_challenge4.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge4.py)
- [run_challenge5.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_challenge5.py)
- [run_continuation1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_continuation1.py)
- [run_continuation2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/run_continuation2.py)
- [tests/test_blind.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_blind.py)
- [tests/test_challenge0.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge0.py)
- [tests/test_challenge1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge1.py)
- [tests/test_challenge2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge2.py)
- [tests/test_challenge3.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge3.py)
- [tests/test_challenge4.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge4.py)
- [tests/test_challenge5.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_challenge5.py)
- [tests/test_continuation1.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_continuation1.py)
- [tests/test_continuation2.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_continuation2.py)
- [tests/test_coverage_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_coverage_gate.py)
- [tests/test_freeze.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_freeze.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_lean_gate.py)
- [tests/test_model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_model.py)
- [tests/test_presentation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_presentation.py)
- [tests/test_prose_citations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/tests/test_prose_citations.py)
- [verify_freeze.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_freeze.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_pins.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/boundary_seed/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
