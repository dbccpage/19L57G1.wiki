# Research reference: f_class_distinctness

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 27 |
| Python / Lean source files | 12 / 2 |
| Test files / statically named test definitions | 6 / 44 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/f_class_distinctness/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
> Not registered in `.github/workflows/verify.yml`.
>
> **Result.**  The five named reading F mu1 representatives are pairwise
> non-isomorphic, as the Lean theorem `five_classes_pairwise_noniso`,
> axiom-clean.  Reading L keeps its sealed three-class proof; reading F
> does not inherit that proof by assertion.
> Completeness of the catalog as *all* minima remains the sealed engine
> enumeration under `Bounds(2,2)` and is **OPEN** as a Lean theorem.
>
> On `R2F` (data `{0,1,2}`, requirement `(1,2)`, genesis datum `0`
> outside the pair):

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/check_coverage.py) | Independent 95% statement and branch gate over this tree's Python. |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/run.py) | Replay the F-class distinctness computation without changing its inputs. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/verify_sources.py) | Read-only custody checks for the sealed inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/CLAIMS.md): Claims: reading-F Challenge-3 class distinctness; CL-FCD-PAIRWISE; CL-FCD-VALID; CL-FCD-WITHIN; CL-FCD-ENGINE
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/README.md): Reading-F Challenge-3 class distinctness; The five; What is not claimed; Running; Pins
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/STATUS.md): f_class_distinctness: status and injection record; Injections

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/classes.py) | Five reading-F Challenge-3 mu1 class representatives, and the L three. Names: genesis_f, genesis_l, mark_f, diag_f, link_f, out_f, in_f, mark_f_swap, diag_f_swap, link_f_swap, out_f_swap, in_f_swap, mark_l, link_l, diag_l, regime_fields, pairwise_noniso, mu1_class_regimes, rep_engine_hits, claim_errors, class_record |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/FClassDistinctness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/FClassDistinctness.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/Inventory.lean)

## Test source map

- [tests/test_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_classes.py): 10 statically named test definitions.
- [tests/test_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_coverage.py): 13 statically named test definitions.
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_evidence.py): 5 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_lean_gate.py): 6 statically named test definitions.
- [tests/test_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_prose.py): 3 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_sources.py): 7 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/check_coverage.py)
- [classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/classes.py)
- [evidence/classes.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/evidence/classes.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/evidence/lean.json)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/.gitignore)
- [lean/FClassDistinctness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/FClassDistinctness.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/run.py)
- [tests/test_classes.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_classes.py)
- [tests/test_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_coverage.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_evidence.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_lean_gate.py)
- [tests/test_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_prose.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/tests/test_sources.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/f_class_distinctness/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
