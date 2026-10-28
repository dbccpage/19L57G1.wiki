<!-- markdownlint-disable MD041 MD033 -->

[◀ Start Here](textbook_start_here) · [🏠 Textbook Hub](textbook_overview) · [🚀 Start Here](textbook_start_here) · [🎬 15s Videos](textbook_video_15s) · [🗺️ Coverage Map](textbook_coverage) · [🌲 Research Trees](textbook_research_trees) · [Unit 01 ▶](textbook_u01_genesis_underivable)

`Part 1 (Frozen Derivation)` · **Act I · The Mark & Inertia (Units 00–04)** · Progress: `[█░░░░░░░░░░░]` (`1 / 75`) · `AuthorityEffect: None`

---

> [!IMPORTANT]
> ### ⚡ 15-Second Soundbite (`U00`) — Read This First
> **Core idea:** Before any theorem can be proved about ⟨⟩, a formal language must be admitted from outside. The mark does not supply one.
>
> - **Classification:** Read the complete unit's status and hypotheses below.
> - **Formal sources:** Read the complete unit's Lean anchors below.
> - **15-Second Takeaway:** Before any theorem can be proved about ⟨⟩, a formal language must be admitted from outside. The mark does not supply one.

---

## 🎬 Act overview (`<= 15.0s`)

This video previews several lessons. Pause it as needed; the complete definition and worked examples are below.

![Act I · The Mark & Inertia (Units 00–04) — 15s Manim Visual](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/manim/act00_pre_genesis_mark.gif)

**[▶ Watch / Download High-Resolution 15s MP4 Video](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/manim/act00_pre_genesis_mark.mp4)** · *Duration verified `<= 15.0s` via `ffprobe` · Built with Manim 0.19.2*

| Reading step | Suggested pause | Unit guide (independent of the Act video's timing) |
| :--- | :--- | :--- |
| **1. Setup** | `0:00–0:03` | **Starting Ledger:** The seed gives exactly one object-language inscription: and instructs that it be treated "as one opaque atomic datum" (prompt/seed_prompt.md §1). The book writes it ⟨⟩. **Why this mark.** Any mark would do. |
| **2. Move** | `0:03–0:07` | **Mechanism:** A mark alone proves nothing. To prove anything, we need a language in which statements are made, and a declared notion of when a statement follows. Neither can be read off ⟨⟩. |
| **3. Result** | `0:07–0:11` | **Established:** Before any theorem can be proved about ⟨⟩, a formal language must be admitted from outside. The mark does not supply one. |
| **4. Boundary** | `0:11–0:15` | **Scope Limit:** This whole unit is about what sits outside. |

---

## 🕹️ Interactive 15-Second Stepping Stones

<details>
<summary><b>🧠 Step 1 · 15-Second Prediction Challenge (Click to test your intuition before reading)</b></summary>

<br>

**Challenge:** Before reading the proof of `U00`, ask: does `Unit 00. The mark and the external constructor` follow from the mark ⟨⟩ alone, or does it depend on the admitted representation and hypotheses listed below?

<details>
<summary><b>Read the answer guide</b></summary>

<br>

> **Answer guide:** Check the complete claim and classification below. A definition is an admission; a theorem depends on its stated hypotheses.

</details>

</details>

<details>
<summary><b>Step 2 · Four reading prompts (take the time you need)</b></summary>

<br>

| 15s Card | Soundbite (`<= 35 words each`) |
| :--- | :--- |
| **1. The Question (`0–15s`)** | The seed gives exactly one object-language inscription: and instructs that it be treated "as one opaque atomic datum" (prompt/seed_prompt.md §1). The book writes it ⟨⟩. **Why this mark.** Any mark would do. |
| **2. The Move (`15–30s`)** | A mark alone proves nothing. To prove anything, we need a language in which statements are made, and a declared notion of when a statement follows. Neither can be read off ⟨⟩. |
| **3. What Holds (`30–45s`)** | Before any theorem can be proved about ⟨⟩, a formal language must be admitted from outside. The mark does not supply one. |
| **4. Where It Stops (`45–60s`)** | This whole unit is about what sits outside. |

</details>

<details>
<summary><b>🗺️ Step 3 · Visual Dependency & Scope Flowchart (Click to Expand)</b></summary>

<br>

```mermaid
flowchart LR
    A["Admitted Ledger & Prerequisites<br/>(U00)"] --> B["Study the Python and Lean sources"]
    B --> C["Classification and hypotheses: see complete unit"]
    C --> D["Boundary: the unit's stated carrier and hypotheses<br/>(AuthorityEffect: None)"]
```

</details>

<details>
<summary><b>🛡️ Step 4 · Claim-Hygiene Boundaries (What This Supports vs. What It Does Not)</b></summary>

<br>

1. **What it supports:** Before any theorem can be proved about ⟨⟩, a formal language must be admitted from outside. The mark does not supply one.
2. **What it does not support:** This whole unit is about what sits outside.
3. **Complete statement:** Read the claim, classification, and hypotheses in the mirrored unit below. Source snapshot: `cd3d202c5742`. Generation does not rerun the unit's checks.
4. **Next test / unit needed:** Proceed to [Unit 01 ▶](textbook_u01_genesis_underivable) or run the unit's Python and Lean check scripts in [`textbook/`](https://github.com/dbccpage/19L57G1/blob/cd3d202c5742e7c0aa3083c92bad86ff03d1d3cf/textbook).

</details>

---

## 📖 Complete Textbook Unit (Unabridged Mirror)

# Unit 00. The mark and the external constructor

**Claim.** Before any theorem can be proved about ⟨⟩, a formal language must
be admitted from outside. The mark does not supply one.
**Status:** admitted. **Lean:** none. **Sources:** `prompt/seed_prompt.md`
§1; `paper/paper.md` §2 and §3.

This unit has no theorem. It sets out what the rest of the book takes for
granted, so that every later theorem can be read for what it is: a precise
result inside a chosen representation, not a result about why that
representation was chosen.

## The mark

The seed gives exactly one object-language inscription:

```
<>
```

and instructs that it be treated "as one opaque atomic datum"
(`prompt/seed_prompt.md` §1). The book writes it ⟨⟩.

**Why this mark.** Any mark would do. The seed needed some inscription to
start from, and `<>` is the one it wrote. Replacing it with `*` or `x`
would change nothing below, because nothing below is allowed to look inside
it.

**The notation is arbitrary.** To a reader, `<>` shows two glyphs, an
opening and a closing, and an empty space between them. The seed forbids
the object language every one of those readings: it may not see "two marks,
an inside, an outside, order, direction, emptiness, containment, a pair, a
string, a set, a point, a relation, a value, or a boundary"
(`prompt/seed_prompt.md` §1). Those are available only to the external
metatheory, unless later admitted and justified.

**The system does not inherit the structure of the inscription.** That ⟨⟩
looks empty does not make the starting state empty, and that it looks like a
pair of brackets does not give the system a notion of pairing. Unit 01's
empty ledger is empty because nothing has been admitted, not because ⟨⟩
"means nothing".

## The external constructor

A mark alone proves nothing. To prove anything, we need a language in which
statements are made, and a declared notion of when a statement follows.
Neither can be read off ⟨⟩.

So someone outside the system supplies them. This book calls that party the
**external constructor**: the declared metatheory together with whoever
chooses, within it, how the starting point is represented. In Genesis the
constructor works in two places.

| Layer | What it supplies | Where |
|---|---|---|
| Metatheory | strings, indices, finite data structures, arithmetic; Lean 4 as the proof checker | `paper/paper.md` §1 and §2 |
| Representation | regimes, judgment forms, instances, rules, demands, admission events, contexts, derivability | `paper/paper.md` §3; `lean4/Derivation/Basic.lean` |

The paper marks the first layer **[declared metatheory]** and the second
**[definition]**. This book marks both **admitted**.

The seed also names a second external role: a caller who presents challenges
(`<a>`, then `<ab>`, then a demand that they be separated). The seed calls
these "metatheoretic interventions", not object-language conclusions
(`prompt/seed_prompt.md` §3). They too come from outside.

## The three layers

Every theorem in this book sits in the third of three layers:

1. **The inscription.** ⟨⟩, opaque.
2. **The admitted representation.** The metatheory and the definitions the
   constructor chose.
3. **The theorem.** A statement proved inside layer 2.

A theorem in layer 3 can be exact, kernel-checked and free of extra
hypotheses, and still say nothing about whether layer 2 was the necessary
choice. That is not a defect of Lean or of Genesis. It is the boundary the
programme investigates: how little must be admitted before anything can be
established, and what each admission buys.

## Outside the system

This whole unit is about what sits outside. Two parties are outside, and
the book counts both as admitted, never as derived: the external
constructor (the metatheory and the chosen representation) and the caller
who presents challenges.

**What the system holds.** Nothing yet. Not even ⟨⟩ is in the ledger in
reading L (Unit 05).

**What the outside does not bring with it.** Admitting a metatheory does not
admit its totalities into the system. Lean has unbounded types such as
`Nat`; the system gets none of them. The constructor is not an observer
inside the system, and the system gets no viewpoint from it. Whatever the
system later holds arrives by named admission events, one at a time, each
with its price (README, **No imports from nowhere**).

## What this unit establishes, and what it does not

It establishes no mathematical fact. It fixes the reading of every later
unit.

It does not claim that Genesis's representation is the only one, or the
best. Other representations of the same seed are possible, and nothing in
this book compares them.

It does not claim that the mark and the representation are unrelated. The
representation was built to honour the seed's restrictions: Genesis keeps
token identity in the metatheory and counts data without naming them
(`paper/paper.md` §2 and §3). That fidelity is a design property, checked by
tests and by the erasure bridge (ledger entry `CL-TOKEN-ERASURE`). It is not
a derivation of the representation from the mark.

## Sources

| Item | Where |
|---|---|
| The inscription and its restrictions | `prompt/seed_prompt.md` §1 |
| Challenges as metatheoretic interventions | `prompt/seed_prompt.md` §3 |
| Declared metatheory | `paper/paper.md` §1, §2 |
| Admitted definitions | `paper/paper.md` §3; `lean4/Derivation/Basic.lean` |
| Token erasure bridge | `paper/paper_claim_ledger.md`, `CL-TOKEN-ERASURE` |


---

[◀ Start Here](textbook_start_here) · [🏠 Textbook Hub](textbook_overview) · [🚀 Start Here](textbook_start_here) · [🎬 15s Videos](textbook_video_15s) · [🗺️ Coverage Map](textbook_coverage) · [🌲 Research Trees](textbook_research_trees) · [Unit 01 ▶](textbook_u01_genesis_underivable)
