# Research reference: second_nofirst

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 34 |
| Python / Lean source files | 11 / 9 |
| Test files / statically named test definitions | 6 / 185 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/second_nofirst/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/STATUS.md):

> `AuthorityEffect: None`.  This rung records and proves; it certifies
> nothing beyond what its own verifiers, receipts, and Lean build show.
> Every count below is dated 2026-09-04.
>
> Challenge: read the sealed estate's first standing obstruction the other
> way.  The question is `PROMPT.md`, frozen by hash before anything else in
> this rung was written; the predictions are `PREDICTIONS.md`, frozen before
> the first computation and before the first Lean build; the computed values
> are `receipts/nofirst.json`, which regenerates byte-identically; the
> proofs are in `lean/`, with the axiom log committed at
> `receipts/lean_axioms.txt` and checked against a fresh build.
>
> - Pinned at `3f44571240a0830a2fa8de639281670f4e50a511`, which was `main` at
>   launch.  Pull request 133 had NOT merged, so `research/second_stream/` is
>   recorded ABSENT at this snapshot in `SOURCE_MANIFEST.json` and its
>   `STATUS.md` was not read.  Only one commit was therefore in play at
>   launch, not two.
> - **2026-09-10 repin (PR 164):** `paper/paper.md` moved on `main` after
>   launch (`5DCA1E8E…` → `6C657F4F…`), which fails `verify_pins.py` at HEAD.
>   Sources and spans were rehashed from HEAD; snapshot is now
>   `233621725ea7b3281a12604f63a0345ac85f9f39`. `research/second_stream/` is
>   present at this snapshot. Frozen texts were not repinned.
> - **2026-09-23 repin (PR 231):** the author-authorized Section 3 correction (#231) edited paper/paper.md
>   (`6C657F4F…` → `8E0A3F23…`).  The pinned span (lines 531-537) still
>   hashes to its recorded value.  Sources and spans were rehashed from HEAD;
>   snapshot is now `16fcffd64fcc8c7299a5dda5bb8b7082dc181c11`.  Frozen texts were not repinned.
> - **Pull request 133 merged while this rung was being built**, at
>   `9b9bea87f0ed3b3bd5be8145b837f91cbaeb3d4d`.  No pinned source moved: it added
>   `research/second_stream/` and appended to the two shared files, and every
>   blob and span this rung pins still hashes to its recorded value at the
>   snapshot AND at HEAD.  So there is no repin, and the snapshot stays where
>   it was; a repin is a logged act and there was nothing to repin.  What it
>   did produce is the trivial conflict the packet anticipated on the two
>   append-only files, resolved by KEEPING BOTH, rung one's block first
>   because it landed first.  `main` was merged into this branch to resolve
>   it; this branch was NOT rebased onto anything, and its base is `main`.
> - One consequence is recorded because it changed a gate.  The write-root
>   scan originally measured this branch against the PIN SNAPSHOT, which was
>   correct until `main` moved: from the snapshot, rung one's whole tree now
>   reads as though this branch had written it.  The scan now measures
>   against the tip of `main` this branch has merged.  The snapshot remains
>   the base for the PINS, where it belongs; it was never the right base for
>   "what did this branch write".
> - The seed's next-rung rule had a tie between this rung and Challenge 2 of
>   the seed.  The author resolved the tie by running both in parallel.  This
>   track is the one named in its own prompt: no first demand.  **The
>   parallel track, write root `research/second_stake/`, owns Challenge 2**,
>   and nothing here answers it, weakens it, or strengthens it.
> - FW-COUNT: this rung makes no claim about the count of declared inputs in
>   either direction.  `receipts/nofirst.json` records
>   `input_count_claim: none`.
> - Rung one's pending extrapolation on the four-item bound belongs to
>   neither track.  Four items are not computed here.
> - FW-LEAD: not applicable, no bet supplied.  The `[OUTSIDE BET]` slot of
>   the operator packet read `none` at launch, so this run scores only its
>   own frozen predictions.

## Freeze precedence

The September 28 author-approved freeze in [Genesis closeout](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/GENESIS_CLOSEOUT.md) governs the bound trees. Preserved 'FREEZE CANDIDATE' or 'not frozen' headers do not undo that later record. This Wiki edits none of those bytes. See [Second derivation](second_derivation_and_freeze).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/check_coverage.py) | The dual ninety-five percent coverage gate, measured from inside this rung. |
| [run_nofirst.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/run_nofirst.py) | Run the rung-two track-one cross-check and write the receipt. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/verify_lean.py) | Build this rung's self-contained Lean package and audit it. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/verify_pins.py) | Verify the sources this rung consumes and the frozen texts it froze. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/CLAIM_LEDGER.md): CLAIM LEDGER: rung two, track one -- no first demand; OB1_REREAD; Stage one: the reconstruction; Stage two: no demand without a stake; Stage two, unpredicted: the demand-inert kinds
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/PREDICTIONS.md): PREDICTIONS: rung two, track one -- no first demand; Declared before the compile: which targets are at the level of a definition; Stage one -- the reconstruction; Stage two -- no demand without a stake; Stage three -- demands propagate
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/PROMPT.md): PROMPT: rung two, track one -- no first demand; The question; The obstruction, cited by pin and never edited; The counting question is not asked here; What is reconstructed and what is native
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/STATUS.md): second_nofirst: rung two, track one -- no first demand; Snapshot and the parallel track; Declared readings; Terminals, each with its scope; The FW-DEF census, total

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [nofirst.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/nofirst.py) | Stage four: the finite cross-check for rung two, track one. Names: Stake, stake_of_commitment, stake_of_one_sided_total, declared_stakes, honour, demands, dishonoured_labelled_pairs, empty_profile_data, Alphabet, alphabet_at, event_kind, Node, enumerate_rectangle, enumerate_by_levels, FirstDemand, first_demand, inert_event_kinds, kind_occurrences, grow_once, all_apart_stake |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/SecondNoFirst.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst.lean)
- [lean/SecondNoFirst/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/AxiomReport.lean)
- [lean/SecondNoFirst/Inert.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Inert.lean)
- [lean/SecondNoFirst/Inherited.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Inherited.lean)
- [lean/SecondNoFirst/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Kernel.lean)
- [lean/SecondNoFirst/NoFirst.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/NoFirst.lean)
- [lean/SecondNoFirst/Propagate.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Propagate.lean)
- [lean/SecondNoFirst/Run.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Run.lean)
- [lean/SecondNoFirst/Stake.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Stake.lean)

## Test source map

- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_census.py): 23 statically named test definitions.
- [test_coverage_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_coverage_gate.py): 18 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_forbidden.py): 47 statically named test definitions.
- [test_nofirst.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_nofirst.py): 52 statically named test definitions.
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_pins.py): 39 statically named test definitions.
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_reconstruction.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/CLAIM_LEDGER.md)
- [FWDEF_CENSUS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/FWDEF_CENSUS.json)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/check_coverage.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/.gitignore)
- [lean/SecondNoFirst.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst.lean)
- [lean/SecondNoFirst/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/AxiomReport.lean)
- [lean/SecondNoFirst/Inert.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Inert.lean)
- [lean/SecondNoFirst/Inherited.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Inherited.lean)
- [lean/SecondNoFirst/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Kernel.lean)
- [lean/SecondNoFirst/NoFirst.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/NoFirst.lean)
- [lean/SecondNoFirst/Propagate.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Propagate.lean)
- [lean/SecondNoFirst/Run.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Run.lean)
- [lean/SecondNoFirst/Stake.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/SecondNoFirst/Stake.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/lean/lean-toolchain)
- [nofirst.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/nofirst.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/pyproject.toml)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/receipts/lean_axioms.txt)
- [receipts/nofirst.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/receipts/nofirst.json)
- [run_nofirst.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/run_nofirst.py)
- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_census.py)
- [test_coverage_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_coverage_gate.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_forbidden.py)
- [test_nofirst.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_nofirst.py)
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_pins.py)
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/test_reconstruction.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_nofirst/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
