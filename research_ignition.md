# Research reference: ignition

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 22 |
| Python / Lean source files | 9 / 2 |
| Test files / statically named test definitions | 4 / 50 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/ignition/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
>
> **Result.** Growth has a precise effect on the sealed carrier's demands,
> and an explicitly scheduled family of productive histories replays at every
> finite horizon. Given any well-formed, rule-free regime whose standing requirements
> are separated (`Good`), the block "grow, grow, demand the fresh pair, mark"
> replays through the sealed step to a `Good` regime with two more data, one
> more form and one more requirement, and does so at every horizon
> (`runHist_replays`, `runState_data`, `runState_reqs`). The construction supplies
> its schedule and mark response; it does not prove liveness of the minimum-response,
> fire-before-growth driver. What the state supplies is proved exactly: after one
> growth step the fresh datum collapses with an admitted datum **iff** that
> datum is mentioned by no instance (`grow_demand_iff`); at a fixpoint that is
> at most one demand (`grow_at_most_one_demand`, settling the
> `two_sided_commitment` conjecture TS-14 on the sealed model); two growth steps
> always create a demand (`two_grows_collapsed`); growth changes no verdict on
> the old data (`grow_keeps_verdicts`) while the block's response changes one
> (`block_is_activity`). A history of bare supplies of any length is lawful and changes nothing
> (`idle_lawful`), so from every `Good` state the idle history and the active
> block both satisfy sealed replay (`idle_and_active_both_lawful`). These
> theorems establish permitted histories, not which history occurs. The sealed
> step takes an event argument; no occurrence law is supplied by that interface.
> This is a scope observation, not a theorem that occurrence is undefinable.
> The operational assumptions are grouped as: growth is
> supplied (L1); a collapsed pair of distinct data is the demand (L2 — the
> sealed closure policy, whose comparison is the index identity and is provably
> not a digest of the profile, `identity_not_signature_determined`); an enabled
> demand is answered (L3). The host schedule, declared bounds and measures,
> fresh-name convention, quotient, and branch choices remain dependencies.
> Neither sufficiency of exactly these three labels nor inclusion-minimality
> of the package is proved. None of the added laws follows from the opaque inscription
> (`supply_no_op`, `inert_history`).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/run.py) | Replay the ignition computations without changing their source inputs. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/verify_sources.py) | Read-only custody checks for the sealed inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/CLAIMS.md): Claims: ignition on the sealed carrier; CL-IG-01 — the idle history is lawful; CL-IG-02 — growth creates exactly the unmentioned pairs; CL-IG-03 — at most one demand per growth at a fixpoint; CL-IG-04 — two growths always create a demand; growth changes no verdict
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/README.md): Ignition on the sealed carrier: the boundary, exactly; 1. The question, in three parts; 2. Starting state: what is reused, and the missing bridge; 3. The contract; 4. Bridge B: demand, growth and event production on the executed carrier

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [ignition.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/ignition.py) | The declared extension on the sealed carrier, executed by the sealed kernel. Names: IgnitionError, mentioned, unmentioned_data, rule_free, well_formed, requirements_separated, good, demands, orbit_demands, verdicts, is_activity, is_inert, Step, fresh_token, grow, fire_at, fire, Realized, drive, growth_demand_record, linked_episodes, disabled_components, route_pair, span_total, reconstruct, fixpoint_census, glyph_demands, represent, fire_first_class_only, retains_all_classes, scripted_events, input_dependent, phantom_grow, regressing_response_example |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Ignition.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/lean/Ignition.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/lean/Inventory.lean)

## Test source map

- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_evidence.py): 4 statically named test definitions.
- [tests/test_ignition.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_ignition.py): 27 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_lean_gate.py): 4 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_sources.py): 15 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/SOURCE_MANIFEST.json)
- [evidence/ignition.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/evidence/ignition.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/evidence/lean.json)
- [ignition.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/ignition.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/lean/.gitignore)
- [lean/Ignition.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/lean/Ignition.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/lean/Inventory.lean)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/run.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_evidence.py)
- [tests/test_ignition.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_ignition.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_lean_gate.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/tests/test_sources.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/ignition/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
