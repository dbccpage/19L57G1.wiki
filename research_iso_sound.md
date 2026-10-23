# Research reference: iso_sound

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 33 |
| Python / Lean source files | 17 / 2 |
| Test files / statically named test definitions | 7 / 56 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/iso_sound/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
> Not registered in `.github/workflows/verify.yml`.
>
> **Result.**  Exhaustive search over a declared finite space found **no**
> pair of regimes on which refined canonical-key equality disagrees with
> brute-force-key equality.  That is evidence at the stated bound, not a
> proof that the implemented key decides isomorphism in general.  The
> sealed Lean field for `CL-ISO-SOUND` stays unresolved.
>
> Well-formed regimes with dummy presentation tokens `d0..d{n-1}`,
> `n_data ≤ 3`, `n_forms ≤ 2`, arity `≤ 2`, `|insts| ≤ 3`.  The
> implemented isomorphism forgets tokens.  Closed-form size **56020**,
> matching the enumeration.  On this run: **5698** refined classes and
> **5698** brute-force classes, `agreement: true`, `falsifier_count: 0`.
>
> The seven mixed regimes from the sealed iso tests sit inside the bound
> and agree pairwise.  They are a named corpus, not the space.
>
> Equal keys on this space do **not** prove `CL-ISO-SOUND`.  The general
> refined-key ⇔ isomorphism bridge remains **OPEN**.  A later bound, or a
> Lean converse, is a different hunt.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/check_coverage.py) | Independent 95% statement and branch gate over this tree's Python. |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/run.py) | Replay the CL-ISO-SOUND hunt without changing its source inputs. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/verify_sources.py) | Read-only custody checks for the sealed inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/CLAIMS.md): Claims: the CL-ISO-SOUND falsifier hunt; CL-IS-BOUND; CL-IS-HUNT; CL-IS-HUNT-DEEP; CL-IS-CORPUS
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/README.md): Iso sound: hunt a CL-ISO-SOUND falsifier; The space; What is not claimed; Running; Pins
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/STATUS.md): iso_sound: status and injection record; Injections

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [corpus.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/corpus.py) | The seven mixed regimes from the sealed iso tests, as a named seed corpus. Names: seed_corpus, in_bounds, corpus_agreement |
| [hunt.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/hunt.py) | Hunt a CL-ISO-SOUND falsifier inside the declared finite space. Names: hunt, first_split, claim_errors |
| [hunt_cl_iso.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/hunt_cl_iso.py) | hunt_cl_iso.py — Standalone Census and Falsification Hunt Runner for CL-ISO-SOUND. Names: encode_key, first_split, run_census, run_sample_sweep, run_deep_hunt, verify_receipt_honesty, main |
| [space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/space.py) | Declared finite regime space for the CL-ISO-SOUND falsifier hunt. Names: form_signatures, instance_slots, req_slots, masks, enumerate_regimes, sample_regimes, regime_record, count_space |
| [stress_adversarial_iso.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/stress_adversarial_iso.py) | stress_adversarial_iso.py — Adversarial Stress Test Suite for CL-ISO-SOUND. Names: run_adversarial_suite |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/Inventory.lean)
- [lean/IsoSound.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/IsoSound.lean)

## Test source map

- [tests/test_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_coverage.py): 13 statically named test definitions.
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_evidence.py): 3 statically named test definitions.
- [tests/test_hunt_cl_iso.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_hunt_cl_iso.py): 13 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_lean_gate.py): 4 statically named test definitions.
- [tests/test_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_prose.py): 2 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_sources.py): 8 statically named test definitions.
- [tests/test_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_space.py): 13 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/check_coverage.py)
- [corpus.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/corpus.py)
- [evidence/hunt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/evidence/hunt.json)
- [evidence/hunt_deep.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/evidence/hunt_deep.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/evidence/lean.json)
- [hunt.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/hunt.py)
- [hunt_cl_iso.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/hunt_cl_iso.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/.gitignore)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/Inventory.lean)
- [lean/IsoSound.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/IsoSound.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/run.py)
- [space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/space.py)
- [stress_adversarial_iso.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/stress_adversarial_iso.py)
- [tests/test_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_coverage.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_evidence.py)
- [tests/test_hunt_cl_iso.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_hunt_cl_iso.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_lean_gate.py)
- [tests/test_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_prose.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_sources.py)
- [tests/test_space.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/tests/test_space.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/iso_sound/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
