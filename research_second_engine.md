# Research reference: second_engine

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 34 |
| Python / Lean source files | 11 / 10 |
| Test files / statically named test definitions | 5 / 152 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/second_engine/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/STATUS.md):

> `AuthorityEffect: None`.  Counts in this file are dated 2026-09-25.  A
> receipt is not a proof; a pin proves only that a source did not move; a
> gate is proved by the defect it fails on, and every injection this
> attempt ran is recorded in `research/second/MANUAL.md` with its observed
> failure.
>
> The seed's challenge three: declare precisely what an engine is,
> enumerate every minimal engine in a declared class formed from the
> surviving stakes of challenge two, the two continuation rules already
> known and the validity rules of challenge one, count every capability
> each engine declares, refuse any engine called one declaration that
> bundles several, and retain all tied minima; with the seed's required
> questions four and ten, whether a minimal engine exists, is unique up to
> isomorphism, and is initial in its class.
>
> It is rung three's leftover X-5, quoted in `CLAIM_LEDGER.md` from two
> pinned spans.  Rung ten found the seed's next-rung rule selected nothing
> and recorded X-5 for the author.  The author's ruling of 2026-09-25,
> recorded verbatim in `research/second/MANUAL.md` and in `CLAUDE.md` and
> pinned here as a span, makes X-5 eligible as a named prerequisite of the
> census and authorizes at most two further research attempts: first
> challenge three, then challenge four.  **This tree is the first.**  It is
> a protocol intervention by the author, not a result of the seed's rule;
> `SEED.md` is unchanged.  It closes before the second opens.

## Freeze precedence

The September 28 author-approved freeze in [Genesis closeout](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/GENESIS_CLOSEOUT.md) governs the bound trees. Preserved 'FREEZE CANDIDATE' or 'not frozen' headers do not undo that later record. This Wiki edits none of those bytes. See [Second derivation](second_derivation_and_freeze).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/check_coverage.py) | The dual ninety-five percent coverage gate, measured from inside this tree. |
| [run_engine.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/run_engine.py) | Run continuation one and write the receipt. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/verify_lean.py) | Build this rung's self-contained Lean package and audit it. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/verify_pins.py) | Verify the sources this tree consumes and the frozen texts it froze. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/CLAIM_LEDGER.md): CLAIM LEDGER: continuation one -- the engine; The leftover this attempt takes, and the ruling that authorizes it; Stage one: the declaration; Stage two: the stakes, in Lean; Stage three: the probe
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/PREDICTIONS.md): PREDICTIONS: continuation one -- the engine; Declared before the compile: the FW-DEF census this tree commits to; Stage one -- the declaration and the stakes, in Lean; Stage two -- the class census, computed; Stage three -- the probe
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/PROMPT.md): PROMPT: continuation one -- the engine; Where the question comes from; The supplied pieces, consumed and never copied; The objects; The question
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/STATUS.md): STATUS: continuation one -- the engine; The question, and where it came from; The readings applied, recorded before the predictions; Source policy, declared before the first compile; What is proved, what is computed, what is open

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [engine_decl.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/engine_decl.py) | Continuation one: the declared engine class and its capability census. Names: Engine, engine_class, literal_class, engine_named, count_minimal, inclusion_minimal, initial_members, shared_capability_pairs, BundleRefused, check_declaration_label, input_tally, moded_rule, EState, SwitchMarker, engine_replay, state_demands, honoured_before, growth_events, Minima, introduced_clause, least_responses, response_events |
| [engine_probe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/engine_probe.py) | Continuation one: the probe of every engine of the declared class. Names: readings, DemandAnswer, PNode, PEdge, Probe, enabled_continuations, build_probe, replay_mismatches, attribution_violations, node_label, edge_label, probe_signature, signature_digest, brute_isomorphic, key_brute_disagreements, responder_crosscheck, delta_json, event_json, probe_payload |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/SecondEngine.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine.lean)
- [lean/SecondEngine/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/AxiomReport.lean)
- [lean/SecondEngine/Carry.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Carry.lean)
- [lean/SecondEngine/Census.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Census.lean)
- [lean/SecondEngine/Engine.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Engine.lean)
- [lean/SecondEngine/Genesis.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Genesis.lean)
- [lean/SecondEngine/IsoKernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/IsoKernel.lean)
- [lean/SecondEngine/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Kernel.lean)
- [lean/SecondEngine/Orbit.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Orbit.lean)
- [lean/SecondEngine/Stake.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Stake.lean)

## Test source map

- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_census.py): 31 statically named test definitions.
- [test_engine.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_engine.py): 47 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_forbidden.py): 21 statically named test definitions.
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_pins.py): 47 statically named test definitions.
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_reconstruction.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/CLAIM_LEDGER.md)
- [FWDEF_CENSUS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/FWDEF_CENSUS.json)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/check_coverage.py)
- [engine_decl.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/engine_decl.py)
- [engine_probe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/engine_probe.py)
- [lean/SecondEngine.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine.lean)
- [lean/SecondEngine/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/AxiomReport.lean)
- [lean/SecondEngine/Carry.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Carry.lean)
- [lean/SecondEngine/Census.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Census.lean)
- [lean/SecondEngine/Engine.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Engine.lean)
- [lean/SecondEngine/Genesis.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Genesis.lean)
- [lean/SecondEngine/IsoKernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/IsoKernel.lean)
- [lean/SecondEngine/Kernel.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Kernel.lean)
- [lean/SecondEngine/Orbit.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Orbit.lean)
- [lean/SecondEngine/Stake.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/SecondEngine/Stake.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/pyproject.toml)
- [receipts/engine.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/receipts/engine.json)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/receipts/lean_axioms.txt)
- [run_engine.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/run_engine.py)
- [test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_census.py)
- [test_engine.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_engine.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_forbidden.py)
- [test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_pins.py)
- [test_reconstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/test_reconstruction.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/second_engine/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
