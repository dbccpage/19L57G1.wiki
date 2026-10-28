<!-- markdownlint-disable MD041 MD033 -->

[🏠 Genesis Wiki Home](Home) · **[🚀 Start Here](textbook_start_here)** · [📚 Textbook Hub](textbook_overview) · [🎬 15s Video Gallery](textbook_video_15s) · [🏛️ Part 2: Institutions](textbook_institutions) · [🗺️ Coverage Matrix](textbook_coverage) · [🌲 Research Trees](textbook_research_trees) · [Unit 00 ▶](textbook_u00_mark_and_constructor)

---

> [!IMPORTANT]
> ### ⚡ The 15-Second Soundbite: Welcome to Genesis (`AuthorityEffect: None`)
> **Begin with one opaque mark `<>`.** Its shape supplies no internal numbers, sets, containers, or rules. The lessons track which structures are admitted and which conclusions follow from them.
>
> - **Zero Prerequisites:** Written for a patient reader with no background in math, formal logic, Python, or Lean.
> - **Read at your own pace:** Short Act videos preview several lessons. Definitions, examples, formal statements, and scope limits follow below.

---

## 🎬 15-Second Manim Entrance (`<= 15.0s`)

![Act I — Pre-Genesis and the Mark <>](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/manim/act00_pre_genesis_mark.gif)

**[▶ Watch / Download High-Resolution 15s MP4](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/manim/act00_pre_genesis_mark.mp4)** · [📜 Read the 15-Second Spoken Script (`128 WPM`)](textbook_video_15s)

---

## 🕹️ Interactive 60-Second Cosmos Tour (Click Any Stage to Preview in 15 Seconds)

<details open>
<summary><b>⚡ Stage 1 · The Opaque Mark & Inertia (Units 00–04) — Click to toggle</b></summary>

<br>

- **15s Soundbite:** Writing `<>` does not create an empty set or a box. Before any rule is admitted, nothing is derivable (`genesis_underivable`), and supplying a label without admitting it changes nothing (`supply_no_op`).
- **Start Reading:** [Unit 00: The mark and the external constructor](textbook_u00_mark_and_constructor) → [Unit 01: Nothing is derivable at genesis](textbook_u01_genesis_underivable)

</details>

<details>
<summary><b>⚡ Stage 2 · Token Erasure & Observational Collapse (Units 05–16)</b></summary>

<br>

- **15s Soundbite:** Admitting two labels `<a>` and `<ab>` gives two numbered data (`0` and `1`), but with no recorded instances, every internal test gives the same answer on both (`R2L_collapsed`).
- **Jump In:** [Unit 05: Readings L and F](textbook_u05_two_readings) → [Unit 16: ⟨A⟩ and ⟨AB⟩ are collapsed](textbook_u16_demand_not_met)

</details>

<details>
<summary><b>⚡ Stage 3 · Witnessed Separation, Cost Ties & Irreflexivity (Units 17–26)</b></summary>

<br>

- **15s Soundbite:** Separating datum 0 from datum 1 cannot be done at cost 1 (`cost1_insufficient_general`). It takes a form plus an instance (`BL` or `BD`), and recording a single fact never forces the general law of irreflexivity (`irrefl_law_not_entailed`).
- **Jump In:** [Unit 17: Demands are irreflexive by guard](textbook_u17_impose_guard) → [Unit 26: Facts never entail irreflexivity](textbook_u26_irrefl_law_not_entailed)

</details>

<details>
<summary><b>⚡ Stage 4 · Quotients, Refusal, Capacity & Represented Kernel (Units 27–50)</b></summary>

<br>

- **15s Soundbite:** Quotients hide what they merge (`quot_barrier`), bounded local views are outrun by growing separation demands (`Pigeonhole`, `G1Class`), and putting the kernel on the books yields the Rule 1 repair-or-extension dichotomy (`Completion`, `Horizon`).
- **Jump In:** [Unit 27: Quotient barrier](textbook_u27_abstraction_barrier) → [Unit 46: Rule 1 in a fixed kernel](textbook_u46_rule_1_in_a_fixed_kernel) → [Unit 50: Horizon](textbook_u50_from_stage_3_to_every_stage)

</details>

<details>
<summary><b>⚡ Stage 5 · Primitive Difference, Higher Cells, Compression & Fidelity (Units 51–74)</b></summary>

<br>

- **15s Soundbite:** Nine readings of difference have scoped countermodels. Signed boundaries cancel twice. Signature quotients preserve declared answers. The notes-diagonal result concerns a separate 64-descriptor family and leaves its denotational bridge open.
- **Jump In:** [Unit 51: Nine readings](textbook_u51_nine_readings_of_one_difference) → [Unit 60: Boundary cancellation](textbook_u60_one_guard_for_every_dimension_and_boundary_cancellation) → [Unit 74: Canonical keys](textbook_u74_renaming_forms_transporting_collapse_and_canonical_keys)

</details>

<details>
<summary><b>⚡ Stage 6 · Part 2: Actors, Institutions, Probing & Uncollapse (Institutions 00–17)</b></summary>

<br>

- **15s Soundbite:** Combining actors into an institution lets a family know claims no single actor knows (`exceeds_three_two_resolution`), prices correspondence as an admission, requires `n(n-1)/2` pair probes to acquire an unknown partition, and characterizes uncollapse by mention delta.
- **Jump In:** [Part 2 Hub](textbook_institutions) → [Inst 00: Actors & Signatures](textbook_i00_presentations_and_families) → [Inst 17: Verdict Boundary](textbook_i17_the_interpreter_boundary_at_verdict_level)

</details>

---

# Start Here: A Reader's Entrance to Genesis

**AuthorityEffect: None.** This page is an entrance for a reader who has not
met this repository, formal logic, Python, or the Lean proof checker before.
It introduces the question the book studies and points you to the first lesson.

---

## 1. We begin with a mark

Everything in this book starts from a single written inscription:

```
<>
```

In the lessons, we write this mark as ⟨⟩.

When you look at `<>` on a page, your eyes see two angled strokes, a left side
and a right side, and an empty gap in the middle. Those features belong to how
the mark is printed on the page. They do not belong to the system we are
studying. Inside the system, ⟨⟩ is treated as one undivided, opaque item.

## 2. A mark does not internally establish a mathematical universe

Writing down a mark does not create numbers, sets, containers, points,
functions, rules of logic, or a surrounding space.

- The mark ⟨⟩ does not establish an empty set.
- The brackets do not establish a box or container with an inside and an outside.
- Writing two different marks, such as ⟨A⟩ and ⟨B⟩, does not by itself give the
  system a way to tell them apart.
- Repeating a letter, such as ⟨AA⟩ or ⟨ARA⟩, does not by itself give the system
  a notion of sameness or a relation between two things.

Until a rule or an observation is explicitly introduced, the system has no way
to compare, count, or derive anything at all.

## 3. Structure must be admitted or derived

Because nothing comes for free from the mark, every piece of machinery used in
this book is tracked on an explicit ledger. Each step is either:

- **Admitted:** chosen and supplied from outside at a stated price — such as
  the background language in which we keep the ledger, a new datum, a new
  relational form, a recorded fact, or a protected requirement.
- **Derived:** proved step by step from what has already been admitted, with no
  hidden assumptions and no skipped steps.

Keeping **admitted** and **derived** separate is the central discipline of the
book. A definition is a choice, not a proof. Showing that a chosen rule works
does not show that it was the only rule that could have been chosen.

## 4. What a witnessed difference is

In ordinary talk, we say two things are different simply because we gave them
different names, like "datum 0" and "datum 1". Inside a formal system, having
two labels in an outside list is not enough.

A **witnessed difference** is a distinction that a specified observation inside
the system can actually detect — for example, a test with one open slot that
succeeds when datum 0 is plugged in and fails when datum 1 is plugged in. When
no available test can tell two items apart, the two items are **observationally
collapsed** relative to that stage of the system, even though their outside
labels differ.

## 5. Why richer structures appear

The progression in this book moves forward only when an earlier, simpler setup
cannot meet an admitted requirement:

1. **At the mark ⟨⟩ (`Unit 00`–`Unit 04`):** Nothing is derivable, supplying a
   label without admitting it changes nothing, and no next step is forced from
   inside.
2. **Admitting data without relations (`Unit 05`–`Unit 16`):** Even after two
   distinct tokens ⟨A⟩ and ⟨AB⟩ are admitted as data, there are no recorded
   facts relating them. Every test gives the same answer on both, so they
   remain collapsed.
3. **Answering a separation demand (`Unit 17`–`Unit 22`):** When an external
   requirement demands that datum 0 and datum 1 be separated, a single
   addition of cost 1 cannot do the job (`Unit 18`). Meeting the demand
   requires admitting both a form and a recorded instance, such as a directed
   link (`Unit 19`) or a self-loop (`Unit 20`), and which repairs are cheapest
   depends on the admitted cost measure (`Unit 21`–`Unit 22`).
4. **Laws, obstructions, and repair (`Unit 23`–`Unit 46`):** Recording a single
   fact never forces a general law such as irreflexivity (`Unit 23`–`Unit 26`).
   When a protected law is admitted alongside observations that merge what the
   law keeps apart, an **obstruction** arises, and the system must either
   repair its observation, extend its carrier, or record a refusal.
5. **Observers, quotients, higher cells, and the interpreter boundary
   (`Unit 47`–`Unit 74`):** Later lessons examine what happens when the
   observer's own views are put on the books, how higher-dimensional boundary
   shells and equivalence quotients behave, and why the interpreter that runs
   a family of transition codes remains distinct from the codes in its family.
6. **Actors and institutions (`Part 2`):** The second part of the book studies
   what happens when several presentations (actors) are combined into a family
   (an institution): how information counts distinguishable classes, when a
   family determines a claim that no single member determines, why
   correspondence across members is an admission, when an institution must
   demur rather than assert, and what it costs to probe an unknown partition.

## 6. What this book is — and what it is not

This book is an **introductory mathematical narrative** through a formal
derivation. It is written so that every step can be read, run on a computer in
a few lines of Python, checked by the Lean 4 proof assistant, and questioned on
its own terms.

- **It is not a proof that the physical universe follows this progression.**
- **It does not derive the physical world from a mark.**
- **A computer check or a formal theorem about a finite ledger is a statement
  about that mathematical model, never an empirical law of nature.**

---

## How to read this book

No prior study of mathematics, logic, Python, or Lean is assumed. Later
lessons contain longer formal statements, so work through their examples
before trying to read every theorem name.

Use three passes for a difficult lesson:

1. Read the question and first-pass example. Say what changes in your own words.
2. Read one definition at a time. Check its symbols against the example.
3. Read the formal statement, its hypotheses, and the limits of the result.

The short videos preview groups of lessons. Pause or replay them as needed;
their fifteen-second duration is not a target for understanding a definition.

1. **First lesson:** Start at [`Unit 00: The mark and the external constructor`](textbook_u00_mark_and_constructor),
   then proceed in order to [`Unit 01: Nothing is derivable at genesis`](textbook_u01_genesis_underivable),
   [`Unit 02`](textbook_u02_underivable_of_empty), and [`Unit 03`](textbook_u03_supply_no_op).
2. **Table of contents and rules of the book:** See [`textbook/README.md`](textbook_overview)
   for the full list of Units 00–74 in Part 1 and the link to Part 2.
3. **Part 2 (Actors and institutions):** After Part 1 (or after `Unit 61` on
   presentations and compression), see [`textbook/institutions/README.md`](textbook_institutions).
4. **Complete theorem-to-lesson map and dependency graph:** See
   [`textbook/derivation_coverage.md`](textbook_coverage).
5. **Module-by-module source audit:** See [`textbook/audit/README.md`](textbook_audit).
6. **15-second video introduction script:** See
   [`textbook/video_script_15s.md`](textbook_video_15s).

