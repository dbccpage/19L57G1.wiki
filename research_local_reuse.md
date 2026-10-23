# Research reference: local_reuse

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 7 / 2 |
| Test files / statically named test definitions | 3 / 37 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/local_reuse/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/README.md):

> **The replay-and-branching statement is true under the stated hypotheses.
> Unrestricted reuse from a bare difference is not a property of the current
> driver.** The unchanged process can answer a declared finite subproblem, keep
> all its tied alternatives, and stop at a result or a recorded bound. Its
> semantic state and its execution context must travel with the restart.
>
> The new proofs import the existing Genesis definitions. The experiments call
> the existing engine. The packet changes no original implementation, frozen
> input, claim ledger, or artifact. The audited source is
> `93853697ed845284ecbb9a9b51a78c9bf5b070cb`; the historical sealed object remains
> `sealed-derivation-v1` at `3100c4ed5ce70d2b6cff6d2ccd3b0251cf918d0a`.
>
> For an admission prefix `p`, suffix `q`, and complete regime `r`, the actual
> Lean replay functions satisfy

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/run.py) | Replay the local-reuse computations without changing their source inputs. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/verify_lean.py) | Compile every local proof and compare its reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/verify_sources.py) | Read-only custody checks for this diagnostic's unchanged Genesis inputs. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/CLAIMS.md): Claim and assumption ledger
- [QUESTION.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/QUESTION.md): Local reuse of the existing process
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/README.md): Reuse at an intermediate state; What is proved; What the unchanged executable demonstrates; Necessary context and counterexamples; Changes of representation and carrier
- [REPRODUCE.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/REPRODUCE.md): Independent replay; Where these checks run
- [REVIEW.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/REVIEW.md): Execution and repair record
- [VALIDATION.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/VALIDATION.md): Local validation

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [audit.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/audit.py) | Deterministic experiments using the unchanged source implementation. Names: AuditFailure, require, sample, descendant_nodes, descendant_keys, replay_cuts, minimum_keys, branch_widths, normalized_records, restart_witness, phase_reset_witness, name_collision_witness, domain_witnesses, transport_witness, multiple_challenges_witness, evidence |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/lean/Inventory.lean)
- [lean/LocalReuse.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/lean/LocalReuse.lean)

## Test source map

- [tests/test_audit.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/tests/test_audit.py): 20 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/tests/test_lean_gate.py): 2 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/tests/test_sources.py): 15 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/CLAIMS.md)
- [QUESTION.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/QUESTION.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/README.md)
- [REPRODUCE.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/REPRODUCE.md)
- [REVIEW.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/REVIEW.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/SOURCE_MANIFEST.json)
- [VALIDATION.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/VALIDATION.md)
- [audit.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/audit.py)
- [evidence/computations.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/evidence/computations.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/evidence/lean.json)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/lean/.gitignore)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/lean/Inventory.lean)
- [lean/LocalReuse.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/lean/LocalReuse.lean)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/run.py)
- [tests/test_audit.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/tests/test_audit.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/tests/test_lean_gate.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/tests/test_sources.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/local_reuse/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
