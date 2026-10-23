# Research reference: full_accounting

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 15 |
| Python / Lean source files | 2 / 0 |
| Test files / statically named test definitions | 0 / 0 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/full_accounting/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/README.md):

> `AuthorityEffect: None.` A chronological ledger of every commit at a
> fixed walk snapshot, written so it can be compared with an independent
> accounting. It amends nothing sealed. It is not a gate.
>
> Companion walk of the *post-seal* trees (container, orientation, second
> seed) is `research/post_seal_walk/`. This folder covers the **whole**
> history, including the sealed derivation.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/verify.py) | Read-only verification of the full-history snapshot ledgers. |

## Reports, assumptions, claims, and operating notes

- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/README.md): Full accounting of this repository; Pin; How to compare with another accounting; Files; Verification boundary
- [census.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/census.md): Comparable census (match these numbers); History; Seal object '052e657'; Walk snapshot '0e781408'; Challenge 3 (frozen artifacts; did not move after r3)
- [era_A_sealed.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/era_A_sealed.md): Era A — sealed derivation (2026-08-11 … 2026-08-16); 2026-08-11 — greenfield in one day; 2026-08-12 — freeze, then the native spine; 2026-08-13 — contact collision and goals 1–5; 2026-08-14 — naturality, capacity, fidelity
- [era_B_seal.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/era_B_seal.md): Era B — seal, isolate, stopping re-run (2026-08-17)
- [era_C_to_F.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/era_C_to_F.md): Eras C–F — after isolate (2026-08-18 … 2026-09-13); C — residuals and gates (2026-08-18 … 20) — 33 commits; D — research native (2026-08-21 … 09-02) — 197 commits; E — boundary and second seed (2026-09-03 … 08) — 188 commits; F — remainder (2026-09-09 … 13) — 136 commits
- [first_appearance.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/first_appearance.md): First appearance of sealed modules (Era A–B); Python kernel (five-file family pattern); Lean 'Derivation/' (sealed window through '052e657'); Coda (not at the walk snapshot); Research trees
- [origin_extra.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/origin_extra.md): Four commits in the expanded origin snapshot
- [path_forward.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/path_forward.md): Complete system, not just a foundation; What is already a system (native); What “complete” still lacks; Path 1 — cleanup of this repository; Path 2 — new repository from a more complex guarded seed
- [prs.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/prs.md): Pull-request census

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [_group.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/_group.py) | Group every commit on the fixed walk snapshot into local indexes. Names: Commit, git_output, loc, era_of |

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/.gitignore)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/README.md)
- [_group.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/_group.py)
- [census.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/census.md)
- [commits_origin_main_shas.tsv](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/commits_origin_main_shas.tsv)
- [commits_shas.tsv](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/commits_shas.tsv)
- [era_A_sealed.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/era_A_sealed.md)
- [era_B_seal.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/era_B_seal.md)
- [era_C_to_F.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/era_C_to_F.md)
- [first_appearance.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/first_appearance.md)
- [origin_extra.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/origin_extra.md)
- [path_forward.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/path_forward.md)
- [prs.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/prs.md)
- [touch_counts.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/touch_counts.txt)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/full_accounting/verify.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
