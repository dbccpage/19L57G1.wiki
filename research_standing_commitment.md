# Research reference: standing_commitment

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 6 / 4 |
| Test files / statically named test definitions | 2 / 22 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/standing_commitment/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/STATUS.md):

> The estate's first standing obstruction, pinned as a span in
> `SOURCE_MANIFEST.json`, records that no object-language endogenous demand
> generator was derived, and that the fixed-radius, fixed-finite-alphabet
> local-strategy class was excluded outright. The machine has a dynamics and
> no source of work.
>
> A local strategy looks at a state and *emits* a next demand. A **standing
> commitment** does not: it is a condition declared once, saying which pairs
> must be kept apart whenever both are held, and it emits nothing. This rung
> asks whether a state that GROWS under such a condition thereby acquires
> demands that were not there before, with no act between the growth and the
> demand.
>
> **It does, and the amount is exact.** Under the commitment that keeps every
> distinct pair apart, one growth step on a state of `n` data adds exactly `n`
> demands. One declaration covers this stated family of growth steps. The
> growth events themselves remain externally supplied.
>
> **This does not close the obstruction, and no sentence here says it does.**
> Positive generation results either take a commitment as an input or use the
> explicitly declared `total`; nothing here produces a commitment. What changes
> is the requirement accounting: separately imposed requirements are replaced
> by one standing declaration. The growth events remain external.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_standing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/run_standing.py) | Run the race and write the receipt deterministically (''--out DIR''). |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', and every theorem named in 'AxiomReport.lean' reported.  A manual receipt: no CI gate runs this file.  Exit 0 on success, 1 with a named failure otherwise. AuthorityEffect: None. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/verify_pins.py) | Verify SOURCE_MANIFEST.json against the snapshot this tree was derived against, and report what has moved since. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/CLAIM_LEDGER.md): Claim ledger — standing_commitment
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/PREDICTIONS.md): Predictions, frozen before the race ran; Chronology, stated exactly; 1. Already obtained (Lean; values, not predictions); 2. The declared family, frozen; 3. Predicted (not yet run at freeze time)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/PROMPT.md): standing_commitment — the native run charter; The question; Write root and seal; Carrier; Refusals in force
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/STATUS.md): standing_commitment: demands as a consequence of growth; Frozen inputs; Declared readings; Terminals, each with its scope; Predictions, disposed

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [standing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/standing.py) | The standing commitment, recomputed independently of Lean, and the race it sets up between growth and discharge. Names: pairs_of, holds_total, holds_adjacent, holds_shared_parity, holds_empty, holds_bounded, commitment, holds, Round, generated_by_growth, race, threshold |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/StandingCommitment.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment.lean)
- [lean/StandingCommitment/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment/AxiomReport.lean)
- [lean/StandingCommitment/Base.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment/Base.lean)
- [lean/StandingCommitment/Commitment.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment/Commitment.lean)

## Test source map

- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/test_forbidden.py): 10 statically named test definitions.
- [test_standing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/test_standing.py): 12 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/STATUS.md)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/.gitignore)
- [lean/StandingCommitment.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment.lean)
- [lean/StandingCommitment/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment/AxiomReport.lean)
- [lean/StandingCommitment/Base.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment/Base.lean)
- [lean/StandingCommitment/Commitment.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/StandingCommitment/Commitment.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/pyproject.toml)
- [receipts/standing_commitment.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/receipts/standing_commitment.json)
- [run_standing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/run_standing.py)
- [standing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/standing.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/test_forbidden.py)
- [test_standing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/test_standing.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/standing_commitment/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
