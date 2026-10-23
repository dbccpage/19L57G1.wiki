# Research reference: limit_and_observer

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 46 |
| Python / Lean source files | 28 / 2 |
| Test files / statically named test definitions | 11 / 193 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/limit_and_observer/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/STATUS.md):

> What was run, what it cost, what missed, and what remains open.
>
> 1. `REQUIREMENTS.md` and `PREDICTIONS.md` were written and committed with only
>    the package's transport `.gitattributes`, before any module of this tree
>    existed, in commit
>    `ef26fc9eb3676e8edd3f4319bfd698c8951e0aad`. Their sha256 values are pinned
>    in `SOURCE_MANIFEST.json` and checked by `verify_pins.py` at that snapshot
>    and at HEAD. Neither has been edited since.
> 2. Pins, kernel, price, proofs, prose, registration, injections.
>
> The commit order is the evidence that the predictions were not written to fit
> the answers. It can be checked with `git log --diff-filter=A` on those two
> paths.
>
> `PREDICTIONS.md` records in full which predictions were informed by
> measurements taken **before** the freeze. Ten of the eighteen were, and each
> says so and names the measurement. Presenting those as discoveries of the run
> would have been the dishonest move available here, and the labels exist so
> that it is not made.
>
> Scored mechanically by `run_price.py` and written into `receipts/price.json`
> under `predictions`. Each row below is the frozen text against what the run
> produced, and `verify_prose.py` fails if a row here disagrees with the score
> in the receipt.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/check_coverage.py) | The independent dual coverage gate for this tree. |
| [run_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/run_price.py) | Write ''receipts/price.json'': the censuses, the two prices, the obstructions, the comparison, and a mechanical scoring of the frozen predictions. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/verify_lean.py) | Rebuild this tree's Lean package from clean and compare the axiom reports. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/verify_pins.py) | Check every pin of research/limit_and_observer, at the snapshot and at HEAD. |
| [verify_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/verify_prose.py) | Bind every number this tree PUBLISHES to the receipt it claims to report. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/CLAIM_LEDGER.md): research/limit_and_observer — claim ledger; LO-01 — The sealed observation discards admission variation where covered; LO-02 — The reading axis has exactly four induced-separation behaviours; LO-03 — The sealed observer is a point of this tree's reader space; LO-04 — The reader is admitted one item at a time
- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/FINDINGS.md): research/limit_and_observer — findings; 0. Before anything: the census; 1. The fact the tree turns on; The sharper form, which was not expected; 2. The table
- [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/MANUAL.md): research/limit_and_observer — manual; The battery, from the repository root; Notes that will save time; The injection record; What injection does not prove
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/PREDICTIONS.md): research/limit_and_observer — predictions, frozen before any module; How to read the labels; P-1 — Population and monotonicity; P-2 — Both sealed bases are observationally vacuous; P-3 — The calibration holds
- [REQUIREMENTS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/REQUIREMENTS.md): research/limit_and_observer — requirements, candidate space, measures; 0. Two words this repository already uses for something else; 1. What is being priced; 1.1 The limit; 1.2 The second observer
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/STATUS.md): research/limit_and_observer — status; Order of the work, which is the evidence; Disclosure, repeated from the freeze; Predictions: the score; The first miss, recorded next to its value

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [code/calibration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/calibration.py) | The calibration: this tree's machinery, run against the sealed answer. Names: satisfies_requirements, separation_demand, calibrate, calibration_report |
| [code/census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/census.py) | The censuses, published before any finding. Names: VacuousFindingRefused, refuse_if_vacuous, population, monotonicity_census, column_kernel, admits_rival, vacuity_census, reading_axis_census, sealed_is_a_reader, chain_census, capacity_census, family_stable, family_novel, control_family_functions, limf_control, rival_derivability_census |
| [code/demands.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/demands.py) | The eight demands, as total decidable predicates of one signature. Names: Situation, reader_relations, obs1_existence, obs2_sub_reader, obs3_rival, obs4_coexistence, renaming_of_each_other, combination_values, obs5_derivability, strict_split_chain_length, limr_refinement, selection_is_fixed, limg_growth, reads_only_the_stage, limf_family_verdict, Demand |
| [code/enumerate_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/enumerate_space.py) | Enumeration of the candidate space: sealed prefixes and reader suffixes. Names: CandidateBudgetRefused, Bounds, iter_sealed_items, sealed_prefixes, superset_prefixes, admissible_shape, inert_context, reader_suffixes, iter_candidates |
| [code/grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/grammar.py) | The judgment grammar, the two derivability bits, and the sealed relation. Names: slot_tuples, contexts, plug, coverage_bit, admission_bit, sealed_derivable, profile, profiles, data_pairs, sealed_relation, collapsed_pairs |
| [code/items.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/items.py) | The item alphabet, the canonical delta order, the two cost measures, and the stated state. Names: NewDatum, NewForm, NewInst, NewRuleAll, NewReader, AddContext, item_key, canonical_delta, is_sealed_item, item_shape_valid, mu1, mu2, StatedState, project, sealed_events, apply_delta, capabilities, item_json, delta_json |
| [code/price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/price.py) | The one pricing routine, and the tie-retention harness. Names: GradeRefused, PricingTrace, ResponseClass, Minimum, below_minimum_exhausted, price_many, price, satisfies_at |
| [code/quotient.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/quotient.py) | The isomorphism quotient on stated states, and the equivariant pair policy. Names: BijectionBudgetRefused, transport_context, serialize_regime, serialize_reader, flatten_context, serialize_state, canonical_state, canonical_regime, automorphisms, pair_orbits, designated_pair, group_by_key |
| [code/readers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/readers.py) | The admitted reader: selection, reading, aggregation, and lawfulness. Names: complement, reading_class, behaviour, reads_at, all_reading_classes, non_constant_reading_classes, all_aggregations, lawful, lawful_aggregations, monotone_aggregations, unlawful_aggregations, Reader, signature, separating_count, separates, induced_relation, induced_blocks, state_lawful, full_selection_reader, sealed_as_reader, iter_readers |
| [code/regime.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/regime.py) | Admitted regimes, the four sealed admission events, and replay. Names: AdmissionRefused, Regime, Supply, AdmitDatum, AdmitForm, AdmitInst, AdmitRuleAll, Impose, step, replay, genesis |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/LimitObserver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/lean/LimitObserver.lean)
- [lean/LimitObserver/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/lean/LimitObserver/AxiomReport.lean)

## Test source map

- [tests/test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_census.py): 14 statically named test definitions.
- [tests/test_enumeration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_enumeration.py): 12 statically named test definitions.
- [tests/test_guards.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_guards.py): 25 statically named test definitions.
- [tests/test_kernel_agreement.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_kernel_agreement.py): 12 statically named test definitions.
- [tests/test_kernel_units.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_kernel_units.py): 62 statically named test definitions.
- [tests/test_obstructions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_obstructions.py): 19 statically named test definitions.
- [tests/test_prefix_certificate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_prefix_certificate.py): 2 statically named test definitions.
- [tests/test_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_price.py): 19 statically named test definitions.
- [tests/test_readers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_readers.py): 14 statically named test definitions.
- [tests/test_refusal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_refusal.py): 4 statically named test definitions.
- [tests/test_review_guards.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_review_guards.py): 10 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.coveragerc](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/.coveragerc)
- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/CLAIM_LEDGER.md)
- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/FINDINGS.md)
- [MANUAL.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/MANUAL.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/PREDICTIONS.md)
- [REQUIREMENTS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/REQUIREMENTS.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/check_coverage.py)
- [code/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/__init__.py)
- [code/calibration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/calibration.py)
- [code/census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/census.py)
- [code/demands.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/demands.py)
- [code/enumerate_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/enumerate_space.py)
- [code/grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/grammar.py)
- [code/items.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/items.py)
- [code/price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/price.py)
- [code/quotient.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/quotient.py)
- [code/readers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/readers.py)
- [code/regime.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/code/regime.py)
- [lean/LimitObserver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/lean/LimitObserver.lean)
- [lean/LimitObserver/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/lean/LimitObserver/AxiomReport.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/lean/lean-toolchain)
- [mypy.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/mypy.ini)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/receipts/lean_axioms.txt)
- [receipts/price.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/receipts/price.json)
- [run_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/run_price.py)
- [tests/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/__init__.py)
- [tests/test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_census.py)
- [tests/test_enumeration.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_enumeration.py)
- [tests/test_guards.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_guards.py)
- [tests/test_kernel_agreement.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_kernel_agreement.py)
- [tests/test_kernel_units.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_kernel_units.py)
- [tests/test_obstructions.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_obstructions.py)
- [tests/test_prefix_certificate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_prefix_certificate.py)
- [tests/test_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_price.py)
- [tests/test_readers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_readers.py)
- [tests/test_refusal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_refusal.py)
- [tests/test_review_guards.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/tests/test_review_guards.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/verify_pins.py)
- [verify_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/limit_and_observer/verify_prose.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
