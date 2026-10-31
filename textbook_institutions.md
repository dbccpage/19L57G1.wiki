<!-- markdownlint-disable MD041 MD033 -->

[🏠 Genesis Wiki Home](Home) · [🚀 Start Here](textbook_start_here) · [📚 Part 1: Frozen Derivation](textbook_overview) · **[🏛️ Part 2: Actors & Institutions](textbook_institutions)** · [🎬 15s Video Gallery](textbook_video_15s) · [🗺️ Coverage Matrix](textbook_coverage) · [🌲 Research Trees](textbook_research_trees)

---

> [!IMPORTANT]
> ### Part 2: Actors & Institutions (`Units 00–17`)
> When several presentations (**actors**) combine into a family (**an institution**), they can jointly determine claims no single member knows (`exceeds_three_two_resolution`). Correspondence across actors is a priced admission, unknown claims force a witnessed **Demur**, and probing an unknown partition over `n` data costs `n(n-1)/2` pair queries.

![Part 2 — Actors and Institutions](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/manim/act10_institutions_synergy_policy.gif)

---

# The Genesis Textbook, part 2: actors and institutions

AuthorityEffect: None. This part teaches four research trees that sit outside
the seal, and the sealed definitions they build on. Nothing here is an input
to `prompt/`, `paper/`, `code/`, `lean4/Derivation/` or `artifacts/`, and
nothing here changes them or the research trees. Where a unit and the Lean
disagree, the Lean wins.

Part 1 (`textbook/units/`) teaches the sealed derivation from the mark
forward. This part starts where the sealed `Compression` namespace hands a
*presentation* and a *family of presentations* to the research trees, and
teaches what those trees proved about actors, institutions, information,
knowledge, authorization, the cost of finding out what another actor can tell
apart, uncollapse and recollapse across regimes, and the interpreter boundary
at verdict level. Begin with the concrete first pass in each lesson. For a reader without
mathematical preparation, the [First steps](textbook_first_steps),
[Reasoning lab](textbook_reasoning_lab), and [Map lab](textbook_map_lab)
introduce tables, functions, witnesses, and recoverability. The
[Number lab](textbook_number_lab) prepares counts and powers before I13–I15.
Part 1's Units 00–02 provide the source/admission boundary. Eighteen worked
openings below connect that boundary to the research models; formal statements
and source classifications are optional on a first pass.

The [2026-10-31 institution reading review](https://github.com/dbccpage/19L57G1/blob/c0474f369111a2ec1433d59d88a74fc5e348af5e/textbook/audit/INSTITUTIONS_READING_REVIEW_2026-10-31.md)
records the selected scope corrections, all eighteen worked introductions,
and the repaired I17 Python checker. This review does not certify every
research proof, hosted layout, or reader comprehension.

The [I00–I03 definition follow-up](https://github.com/dbccpage/19L57G1/blob/c0474f369111a2ec1433d59d88a74fc5e348af5e/textbook/audit/INSTITUTION_FOUNDATIONS_READING_REVIEW_2026-10-31.md)
keeps one table through signatures, representatives, lookup rules and
class counts. It separates those roles, folds source proofs after visible
explanations, and adds six [changed-example tasks](textbook_reading_formal_practice#institution-foundations-i00i03)
with [separate answers](textbook_reading_formal_answers#institution-foundations-i00i03).
The review states the remaining semantic and learner-evidence limits.
The [I04–I07 follow-up](https://github.com/dbccpage/19L57G1/blob/c0474f369111a2ec1433d59d88a74fc5e348af5e/textbook/audit/INSTITUTION_ALIGNMENT_READING_REVIEW_2026-10-31.md)
then separates combined lookup, input alignment, correspondence and
observer requirements, append versus replacement, and stationary steps.
Its six [practice tasks](textbook_reading_formal_practice#combined-reports-and-loss-i04i07)
have [separate answers](textbook_reading_formal_answers#combined-reports-and-loss-i04i07).
The [I08–I11 follow-up](https://github.com/dbccpage/19L57G1/blob/c0474f369111a2ec1433d59d88a74fc5e348af5e/textbook/audit/INSTITUTION_POLICY_READING_REVIEW_2026-10-31.md)
separates target agreement, encoded fallback reports, approval conditions
and pair-policy labels. Six [practice tasks](textbook_reading_formal_practice#targets-policies-and-identity-i08i11)
have [separate answers](textbook_reading_formal_answers#targets-policies-and-identity-i08i11).
The [I12–I17 continuation](https://github.com/dbccpage/19L57G1/blob/c0474f369111a2ec1433d59d88a74fc5e348af5e/textbook/audit/INSTITUTION_ACQUISITION_READING_REVIEW_2026-10-31.md)
adds smaller acquisition, regime-update and interpreter definitions,
corrects finite populations and makes consistency, promises, alignment
and support-witness conditions explicit. Eight further
[practice tasks](textbook_reading_formal_practice#acquisition-changing-views-and-interpreters-i12i17)
have [separate answers](textbook_reading_formal_answers#acquisition-changing-views-and-interpreters-i12i17).

## Sources

| Code | Where | Revision |
|---|---|---|
| sealed `Compression` | `lean4/Derivation/Compression.lean` | `main` at `e673fde43809dc15c0ff87849d4eb0f1f60f8f4d` (2026-10-28) |
| `uncollapse` | `research/uncollapse/lean/ResearchUncollapse.lean` (merged #275) | the same |
| `two_theorems` | `research/two_theorems/lean/ResearchTwoTheorems/` (merged #277) | the same |
| `interpreter_verdict` | `research/interpreter_verdict/lean/ResearchInterpreterVerdict.lean` (merged #278) | the same |
| `actor_institution` | `research/actor_institution/lean/ResearchActorInstitution/` (merged #284) | the same |

Each unit quotes Lean by file and line; the line numbers are those of the
revision above. Axiom reports are read from each tree's `AxiomReport.lean`
output as pinned in its `TREE_CONTRACT.json`; every theorem quoted in this
part depends on at most `propext` and `Quot.sound`, and a unit says so in
its Sources.

## Status marks

The marks are part 1's (`textbook/README.md`): **admitted**, **derived**,
**verified finite**, **conditional**, **open**. One addition for this part:
**refuted** marks a conjecture that the research tree disproved with a
witness proved in Lean. A refutation is a derived result about a
proposal, and the unit says what replaced the proposal.

**derived** is always relative to the admitted definitions. The
definitions of this part (a presentation is a function, a family is a
list, knowing is factoring through the family's representative) are
chosen, not proved. Each unit names, under **What you need first**, the
admitted definitions its claim depends on, and Unit 00 names the price of
the two that everything else uses.

## Kinds of code

| Label | What it is | Trust |
|---|---|---|
| Lean (Genesis) | Copied from `lean4/Derivation/Compression.lean`. | Checked by Lean's kernel when Genesis builds. The authority. |
| Lean (research) | Copied from a research tree's `lean/`. | Checked by Lean's kernel when that tree's `verify.py --check` runs (`lake build`, then the tree's `AxiomReport.lean` against its contract). Not part of Genesis's build or `artifacts/lean_axioms.txt`. |
| Python (research) | Copied from `research/actor_institution/model.py` or `research/two_theorems/model.py`. | Tested by that tree's `tests/`. Tied to the Lean by executable checks, never by proof. |
| Gloss | Pseudocode written for this book. | Unchecked. A translation aid only. |

This part writes no Lean of its own. Every theorem it teaches is in a tree
that a verifier builds; the book quotes, it does not prove. Each unit that
makes a computational point has a script in `checks/` that imports the
research tree's own Python. Run it from the repository root:

```
python textbook/institutions/checks/i00_signatures.py
```

A check script is a finite sample or an exhaustive check over a declared
bound, and its docstring says which. It never promotes a result: the mark
of a claim is the mark its Lean earns.

## Notation

A **presentation** is a function `p : Nat → Nat`. The book reads it only on
a **carrier** `D : List Nat`, a finite list of data numbers, and writes it
as the table of its values there: on the carrier `[0, 1, 2]`,
`p1 = (0, 1, 0)` means `p1 0 = 0`, `p1 1 = 1`, `p1 2 = 0`. Two data with
the same value are *merged* by `p`; two with different values are *told
apart* (the Lean says *separated*). A table is the finite object the
system can hold; the function is Lean's (Unit 00, Outside the system).

A **family** is a list of presentations, `Q : List (Nat → Nat)`. The
research trees call a family an *institution* and a presentation read as a
member of one an *actor*. This part uses the trees' words and says, in
Unit 00, exactly what the words are attached to.

The **signature** of a datum under a family is the list of the members'
values at it, in family order. Two data with the same signature are merged
by every member; the family cannot tell them apart.

## The dependency graph

These are recorded unit dependencies. The list does not certify that
every conceptual prerequisite has been taught; use the beginner routes
above and the worked examples before the formal proof.

| Unit | Needs |
|---|---|
| [00](textbook_i00_presentations_and_families) | part 1 Units 00, 01 (the mark; admitted definitions) |
| [01](textbook_i01_representative_exact) | 00 |
| [02](textbook_i02_knowing_is_factoring) | 00, 01 |
| [03](textbook_i03_information_counts_classes) | 00, 01, 02 |
| [04](textbook_i04_family_knows_more) | 00, 02, 03 |
| [05](textbook_i05_correspondence_is_an_admission) | 02, 04 |
| [06](textbook_i06_degradation_and_loss) | 02, 03, 04 |
| [07](textbook_i07_long_chains_go_stationary) | 03 |
| [08](textbook_i08_determination_is_not_truth) | 02, 03 |
| [09](textbook_i09_assert_or_demur) | 02 |
| [10](textbook_i10_scoped_authorization) | 09 |
| [11](textbook_i11_same_and_apart_outcomes) | 02, 09, 10 |
| [12](textbook_i12_probing_an_actor) | 00, 02 |
| [13](textbook_i13_the_probe_lower_bound) | 00, 12 |
| [14](textbook_i14_the_complete_table_acquires) | 12, 13 |
| [15](textbook_i15_fixing_a_partition_and_the_promised_count_refutation) | 03, 12, 13, 14 |
| [16](textbook_i16_uncollapse_and_recollapse) | 05, 11 |
| [17](textbook_i17_the_interpreter_boundary_at_verdict_level) | 02, 05 |

## Unit template

Part 1's eight sections, in its order: **Claim**, **What you need first**,
**The theorem**, **The proof, step by step**, **The same fact in Python**,
**Outside the system**, **What it shows, and what it does not**,
**Sources**. The Sources table of this part has one extra row, **Ledger**,
naming the claim-ledger row the unit teaches (`TT-nn` in
`research/two_theorems/CLAIMS.md`, `AI-nn` in
`research/actor_institution/CLAIMS.md`, `Un` in
`research/uncollapse/CLAIMS.md`, `Vn` in
`research/interpreter_verdict/CLAIMS.md`).

## Contents

| Unit | Claim | Lean | Status | Written |
|---|---|---|---|---|
| [00](textbook_i00_presentations_and_families) | A presentation, a family, a signature: what an actor and an institution are attached to | `Compression.sigList`, `Compression.SigEq`, `Institution.Institution` | admitted | yes |
| [01](textbook_i01_representative_exact) | The family's representative merges exactly the data the family cannot tell apart | `Compression.pQ_exact` | derived | yes |
| [02](textbook_i02_knowing_is_factoring) | Knowing a claim is factoring through the representative; equivalently, equal signatures force equal values | `Institution.knows_iff_determined` | derived | yes |
| [03](textbook_i03_information_counts_classes) | Information counts signature classes; a known question adds none, an unknown question adds at least one | `Institution.knows_iff_information_eq` | derived | yes |
| [04](textbook_i04_family_knows_more) | A family knows what no member knows, exactly when every pair the claim tells apart is told apart by some member and every member merges one; for nonempty families three distinct data and two members are the least | `Inst.exceeds_iff`, `Inst.exceeds_three_two_resolution` | derived | yes |
| [05](textbook_i05_correspondence_is_an_admission) | Correspondence across members is an admission, and names are not | `Inst.correspondence_matters`, `Inst.knows_rename`, `Correspondence.sharp_pullback_iff` | derived | yes |
| [06](textbook_i06_degradation_and_loss) | Degradation: known members are inert, a digest hides the exceeding, a lost member leaves a false consensus, and a member cannot locate its own guess | `Inst.aggregate_hides_exceeding`, `Inst.consensus_after_loss`, `Reading.own_guess_invisible` | derived | yes |
| [07](textbook_i07_long_chains_go_stationary) | A finite extension chain longer than the fixed carrier has a stationary step, and nesting a subfamily is inert | `Chain.long_chain_stationary`, `Reading.nest_inert` | derived | yes |
| [08](textbook_i08_determination_is_not_truth) | Determination is not target agreement; target membership and agreement are separate hypotheses | `Chain.determination_not_truth`, `Chain.truth_from_admitted_target` | derived | yes |
| [09](textbook_i09_assert_or_demur) | Assert or demur: a demurral carries a witness and names the question that would settle it, and the demurred claim is always grounded | `Policy.demur_carries_witness`, `Policy.residual_answerable`, `Policy.demurred_known` | derived | yes |
| [10](textbook_i10_scoped_authorization) | A rule that authorizes only known claims refuses every residual, and authorization is not correctness | `Policy.scoped_sound_refuses_residual`, `Policy.authorization_not_correctness` | conditional | yes |
| [11](textbook_i11_same_and_apart_outcomes) | "Same" is never supported and "apart" is never refuted; identity is scoped to the family | `Policy.same_never_supported`, `Policy.scoped_identity_not_absolute` | derived | yes |
| [12](textbook_i12_probing_an_actor) | Probing an actor: the transcript, why two actors that answer alike are the same to the prober, and why finite tables suffice | `Acquisition.run_congr`, `FiniteQuestions.encoding_faithful` | admitted, derived | yes |
| [13](textbook_i13_the_probe_lower_bound) | Below `n(n−1)/2` probes some pair is never asked, and an actor that merges it has the same transcript | `Acquisition.lower_bound`, `Acquisition.transcripts_identical_capabilities_differ` | derived | yes |
| [14](textbook_i14_the_complete_table_acquires) | The complete table is sharp for every actor, so the cost is exact, and compresses into `⌈log₂ k⌉` views | `Acquisition.acquisition_cost_exact`, `Acquisition.log_views`, `Sufficiency.sharpObserver_congr` | derived | yes |
| [15](textbook_i15_fixing_a_partition_and_the_promised_count_refutation) | An evaluator sharp for every consistent actor fixes one partition; the promised-count conjecture is refuted at `n = N` under "exactly `N`" | `Acquisition.acquires_implies_fixes`, `Acquisition.exact_promise_zero_probes_two` | derived, refuted, open | yes |
| [16](textbook_i16_uncollapse_and_recollapse) | Uncollapse requires a mentioning instance on well-formed regimes, recollapse alters existing views, and family collapse requires correspondence maps | `ResearchUncollapse.uncollapse_only_by_mention_delta`, `ResearchUncollapse.collapsedInR_rename_cons`, `RegimeBridge.recollapse_changes_views` | derived | yes |
| [17](textbook_i17_the_interpreter_boundary_at_verdict_level) | At reflective worlds the laws fix `rstep`, verdict separation requires a different code and a failing guard, and a lawful diagonal escapes iff no code is lawful | `ResearchInterpreterVerdict.lawful_unique_at`, `ResearchInterpreterVerdict.vsep_uncoded_wf`, `Diagonal.lawful_escape_iff` | derived, refuted, open | yes |

The order follows the dependency graph. Every unit in this table is written and
paired with an executable check script in `textbook/institutions/checks/`.

