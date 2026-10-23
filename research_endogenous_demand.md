# Research reference: endogenous_demand

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 35 |
| Python / Lean source files | 18 / 3 |
| Test files / statically named test definitions | 9 / 102 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/endogenous_demand/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
> Not registered in `.github/workflows/verify.yml`.
>
> **Outcome B** for class `C_reqs`, with an explicit **OPEN** remainder on the
> instance channel.
>
> A demand in the sealed machine is a member of `Regime.reqs`.  The event
> language is the six constructors of `Event`.  Lean proves that a pair
> enters `reqs` if and only if a successful `impose` of that pair occurs in
> the replayed history (`replay_reqs_iff_impose`), and therefore that E2 of
> the brief — a new requirement with no supplying `impose` at that step —
> is unsatisfiable on this class (`e2_on_C_reqs_unsat`).  Responses
> (`applyDelta`) never write `reqs`.  Both sealed Challenge-3 histories
> (readings L and F) write `reqs` by `impose`, not by admission.
>
> This is not a claim that nothing can ever be owed.  It is a claim about
> the sealed `reqs` channel as E2 writes it.  A never-selects reader of
> admitted instances (the represented-execution analogue) can return a pair
> that is not in `reqs`; that is candidate I1, **OPEN**, and outside
> `C_reqs`.  Closing it would need a grammar production of instances, or a
> weakened E2 the brief does not state.
>
> The word *endogenous* is the brief's word for E1 ∧ E2 ∧ E3 ∧ E4.  No row
> of the candidate census is labelled that way.  Standing growth
> (`SC-8`, `CL-IG-02`), declared closure (`CL-CLOSURE-POLICY`), and the
> reflective generator (`generation_never_dries`) remain what those trees
> said: not an object-language demand on this channel.  Dynamics
> (sustained vs terminating) are not applicable inside `C_reqs`: there is
> no generator there.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/check_coverage.py) | Independent 95% statement and branch gate over this tree's Python. |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/run.py) | Replay the reqs-channel computations without changing their source inputs. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify_sources.py) | Read-only custody checks for the sealed inputs this family consumes. |
| [verify_termination.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify_termination.py) | Verification of constructive finite termination obstruction (OB-1) under minimum-response selection. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/CLAIMS.md): Claims: the reqs channel of the sealed event grammar; CL-ED-OUTCOME; CL-ED-CLASS; CL-ED-STEP; CL-ED-IMPOSE
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/README.md): Endogenous demand: the reqs channel; Class 'C_reqs'; Running; Pins; Not claimed
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/STATUS.md): endogenous_demand: status and injection record; Injections; What this tree does not claim

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [candidates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/candidates.py) | Enumerated candidates on the reqs channel, each with a named failing clause. Names: host_next_demand, host_holds, witness_c1, witness_c2, witness_c3, witness_c4, witness_c5, witness_c6, witness_c9, witness_i1, census_errors, candidate_record, mutated_endogenous, mutated_narrow |
| [grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/grammar.py) | Python mirror of the sealed reqs channel. Names: is_impose, imposes_in, reqs_of, last_event_extends_reqs, e2_violation, constructor_cases, reading_replays, prefix_without_impose, grammar_record |
| [reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/reader.py) | Never-selects reader of admitted instances. Names: lookup_binary, read_pairs, read_pairs_of_regime, reader_source_violations |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/EndogenousDemand.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/EndogenousDemand.lean)
- [lean/EndogenousDemandObstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/EndogenousDemandObstruction.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/Inventory.lean)

## Test source map

- [tests/test_candidates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_candidates.py): 16 statically named test definitions.
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_evidence.py): 4 statically named test definitions.
- [tests/test_grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_grammar.py): 9 statically named test definitions.
- [tests/test_injections.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_injections.py): 26 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_lean_gate.py): 14 statically named test definitions.
- [tests/test_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_prose.py): 4 statically named test definitions.
- [tests/test_reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_reader.py): 9 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_sources.py): 14 statically named test definitions.
- [tests/test_termination.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_termination.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/STATUS.md)
- [candidates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/candidates.py)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/check_coverage.py)
- [evidence/candidates.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/evidence/candidates.json)
- [evidence/grammar.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/evidence/grammar.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/evidence/lean.json)
- [grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/grammar.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/.gitignore)
- [lean/EndogenousDemand.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/EndogenousDemand.lean)
- [lean/EndogenousDemandObstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/EndogenousDemandObstruction.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/pyproject.toml)
- [reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/reader.py)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/run.py)
- [tests/test_candidates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_candidates.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_evidence.py)
- [tests/test_grammar.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_grammar.py)
- [tests/test_injections.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_injections.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_lean_gate.py)
- [tests/test_prose.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_prose.py)
- [tests/test_reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_reader.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_sources.py)
- [tests/test_termination.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/tests/test_termination.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify_sources.py)
- [verify_termination.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/endogenous_demand/verify_termination.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
