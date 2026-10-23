# Research reference: s9_obligations

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 36 |
| Python / Lean source files | 14 / 5 |
| Test files / statically named test definitions | 5 / 208 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/s9_obligations/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/STATUS.md):

> AuthorityEffect: None.  This run proposes; it amends nothing sealed.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_axiom_lattice.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/run_axiom_lattice.py) | Write the P1 receipt: ''receipts/axiom_lattice.json''. |
| [run_morphism_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/run_morphism_classes.py) | Write the P2 receipt: ''receipts/morphism_classes.json''. |
| [run_witness_types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/run_witness_types.py) | Write the P3 receipt: ''run_witness_types.py --out DIR'' (default ''receipts'').  Deterministic; no timestamps, paths, or environment data in the output.  AuthorityEffect: None. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/verify_lean.py) | Build this tree's Lean package and audit the axiom reports it prints. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/verify_pins.py) | Verify the S9-obligations tree's source manifest against the repository. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/CLAIM_LEDGER.md): CLAIM_LEDGER -- S9 obligations run (PROMPT.md step 30); Declarations (recorded for the definition of done; not claims); Claims
- [P1_FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/P1_FINDINGS.md): P1 -- S9.1, the axiom lattice (PROMPT.md steps 5-12; step 13 proposed); 0. Declarations, fixed before anything was enumerated; 1. Step 5 -- the clause counts; 2. Step 8 -- the sweep, and whether N = 4 completed; 3. Step 9 -- the lattice of extents, not of syntax
- [P2_FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/P2_FINDINGS.md): P2 -- S9.2, morphism classes and initiality: findings; 1. Declarations (step 15), made before computing; 2. The 'D2_initial_pointed' cell (step 14); 3. The classification table (step 16); 4. Ties retained (step 17)
- [P3_FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/P3_FINDINGS.md): P3 -- S9.3, proof-relevant witness types below function spaces; Round-2 repairs, recorded; Round-1 repairs, recorded; Bounded, first; Step 21 -- the witness-type layer against A2's bill
- [PREFLIGHT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/PREFLIGHT.md): PREFLIGHT -- S9 obligations run, PROMPT.md steps 1-4; Step 1. The prompt's blob id and the snapshot commit; Step 2. Write root and sealed paths; The numbering convention; Step 3. Pins
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/PROMPT.md): 19L57G1 research run -- S9 bullets 1-3: closed, bounded, or named; What already exists, and exactly what it says; Preflight; P1 -- S9.1, the axiom lattice; P2 -- S9.2, morphism classes and initiality
- [PROPOSED_S9.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/PROPOSED_S9.md): PROPOSED_S9 -- replacement text for S9.1, S9.2, S9.3 (PROMPT.md step 32); S9.1 -- the axiom lattice: narrowed, with the residual written; S9.2 -- morphism classes: discharged with scope; S9.3 -- witness types: discharged with scope, as a boundary; F3 -- the fidelity lattice: a separate diff, labelled by definition
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/STATUS.md): STATUS -- S9 obligations run (PROMPT.md steps 29 and 31); Outcome, one line per bullet; Terminals; S9.1 (P1 and its Lean stage); S9.2 (P2 and its Lean stage)

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [axiom_lattice.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/axiom_lattice.py) | P1 -- S9.1, the axiom lattice (PROMPT.md steps 5-12). Names: TransferDefinition, RefusedCarrier, refusal_record, check_carrier_bound, Clause, enumerate_clauses, swap_orbits, generating_clauses, clause_space_report, relation_from_mask, RelationTable, pattern_set, build_table, clause_extent, clause_holds, literal_extent, render_pointed, TransferVerdict, transfer_extent, reflexive_classes_from_raw_census, transfer_extent_from_raw_census, transfer_verdict, literal_transfer, entails_irreflexivity, witnessed_model, Lattice, meet_closure, describe_extent, full_relation_classes, one_point_full_class, two_point_full_class, render_extent_relations, f3_decision, analyze_transfer, audit_classifier, lean_target_evidence, analyze_fragment, extent_keys, closure_restriction, f3_terminal, transfer_terminal, build_receipt |
| [common.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/common.py) | Shared apparatus for the S9-obligations research tree. Names: receipt_header, assert_inside_tree, receipt_bytes, write_receipt, render_relation |
| [morphism_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/morphism_classes.py) | P2 -- S9.2: morphism classes and initiality of two-element objects. Names: class_members, class_mask, class_name, class_sort_key, ObjectClass, is_object, objects, render_pointed, relation_bits2, candidate_name, alias_of, Candidate, raw_candidates, quotient_candidates, condition_mask, morphisms, satisfied_mask, build_accept, relation_mask, base_keys, Cell, Sweep, sweep, sweep_direct, d2_pointed_maps_direct, shape, bounded_result, witness_label, GroupSpec, select_cells, group_report, no_p_summary, witness_groups, witness_json, table_rows, admitting_masks, ties, initial_matrix, failure_summary, d2_cell_record, same_cells, declared_bounds, compute, terminal_list |
| [witness_types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/witness_types.py) | P3 -- S9.3, proof-relevant witness types below function spaces. Names: BelowFunctionSpaces, refuse_map_as_datum, refuse_composition, refuse_quotient, refuse, ordered_pairs, pair_index, token_names, store_tokens, render_assignment, enumeration_choices, declared_assignment_count, full_space_count, declared_cell_assignment_count, cell_is_enumerated, enumerate_space, is_witnessed, is_irreflexive, Question, presence_questions, count_questions, share_questions, token_questions, vocabulary, vocabulary_size_formula, evaluate, answer_vector, differing_questions, Keyer, carrier_bijections_fixing_designated, token_bijections, act_mask, transport, Transporter, least_transport, family_isomorphic_metatheory, token_degree_multiset, intersection_profile, common_token_count, count_vector, invariants, invariant_tuple, group_by_key, refines, separating_pairs, Invisible, pairs_within, first_split, least_pair, invisible_pairs, render_pair, analyze_space, analyze_cell, lean_definition, lean_targets, numbering_note, build_receipt, write |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/S9Obligations.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations.lean)
- [lean/S9Obligations/AxiomLattice.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/AxiomLattice.lean)
- [lean/S9Obligations/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/AxiomReport.lean)
- [lean/S9Obligations/MorphismClasses.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/MorphismClasses.lean)
- [lean/S9Obligations/WitnessTypes.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/WitnessTypes.lean)

## Test source map

- [test_axiom_lattice.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_axiom_lattice.py): 55 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_forbidden.py): 39 statically named test definitions.
- [test_morphism_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_morphism_classes.py): 35 statically named test definitions.
- [test_verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_verify_pins.py): 36 statically named test definitions.
- [test_witness_types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_witness_types.py): 43 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/CLAIM_LEDGER.md)
- [P1_FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/P1_FINDINGS.md)
- [P2_FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/P2_FINDINGS.md)
- [P3_FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/P3_FINDINGS.md)
- [PREFLIGHT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/PREFLIGHT.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/PROMPT.md)
- [PROPOSED_S9.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/PROPOSED_S9.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/STATUS.md)
- [axiom_lattice.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/axiom_lattice.py)
- [common.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/common.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/.gitignore)
- [lean/S9Obligations.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations.lean)
- [lean/S9Obligations/AxiomLattice.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/AxiomLattice.lean)
- [lean/S9Obligations/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/AxiomReport.lean)
- [lean/S9Obligations/MorphismClasses.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/MorphismClasses.lean)
- [lean/S9Obligations/WitnessTypes.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/S9Obligations/WitnessTypes.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/lean/lean-toolchain)
- [morphism_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/morphism_classes.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/pyproject.toml)
- [receipts/axiom_lattice.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/receipts/axiom_lattice.json)
- [receipts/morphism_classes.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/receipts/morphism_classes.json)
- [receipts/witness_types.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/receipts/witness_types.json)
- [run_axiom_lattice.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/run_axiom_lattice.py)
- [run_morphism_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/run_morphism_classes.py)
- [run_witness_types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/run_witness_types.py)
- [test_axiom_lattice.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_axiom_lattice.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_forbidden.py)
- [test_morphism_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_morphism_classes.py)
- [test_verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_verify_pins.py)
- [test_witness_types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/test_witness_types.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/verify_pins.py)
- [witness_types.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/s9_obligations/witness_types.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
