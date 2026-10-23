# Research reference: magnification

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 9 / 4 |
| Test files / statically named test definitions | 4 / 40 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/magnification/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
>
> **Result.** The package defines a relation over the sealed carrier and
> checks the six exports at their recorded representatives: 5240 nodes, 5498
> edges, 4546 minimum-response rounds and 952 supplies. Each expanded fan has
> one edge per computed orbit demand and minimum key, with the actual event
> block bound to the response. These are finite computations using the sealed
> algorithms; identifying them with the full Lean relation remains conditional
> on the unproved orbit and quotient bridges.
>
> The path theorems permit splitting and continuing a recorded path with the
> whole state and the same measure and supply policy. `Rooted` starts after
> the declared seed round. `fire_rename` transports `Fire` under datum
> renamings; it does not establish invariance of `EngineStep` or the solver
> under every datum-and-form isomorphism. A two-step check compares freshly
> replayed raw successors with the exported DAG on 823 eligible nodes, using
> one deterministic raw representative per computed key. Three sampled
> restarts agree through four layers. These finite checks do not discharge
> the general transport obligation.
>
> `induced` is a declared constant map from settings to `R2L`. It ignores
> every field and requires no difference witness. Its equality theorem records
> that definition; it does not derive a restart from a primitive difference.
> For an existing `Good` state, `bare_round_embeds` proves three fresh-form
> responses valid at any distinct admitted pair. It establishes neither an
> embedding of whole trees nor preservation of minimum classes.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/run.py) | Replay the census without changing its source inputs. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/verify_sources.py) | Read-only custody checks for the sealed inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/CLAIMS.md): Claims: the engine's class, restart, and magnification; CL-MG-01 — a minimum carries no rule item; CL-MG-02 — the engine's step as a relation; CL-MG-03 — every step decodes to a sealed event block; CL-MG-04 — statuses and complete fans at exported representatives
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/README.md): Magnification: the engine as a relation, restart at any state, and what a difference carries; 1. Bridge one: the engine's class as a relation; 2. Bridge two: restart at any state; 3. Bridge three: magnification; 4. The answer to the question

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [magnification.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/magnification.py) | The sealed exports against the engine's class, and the restart and magnification experiments — all through the sealed kernel. Names: ClassError, Export, load, delta_from_json, parse_target, expected_status, classes_of, check_export, brute_automorphisms, brute_orbit_demands, brute_orbit_check, successor_classes, restart_check, restart_from_node, seed_responses, magnification_check, census |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/EngineClass.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/EngineClass.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/Inventory.lean)
- [lean/Magnification.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/Magnification.lean)
- [lean/Restart.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/Restart.lean)

## Test source map

- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_evidence.py): 6 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_lean_gate.py): 3 statically named test definitions.
- [tests/test_magnification.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_magnification.py): 17 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_sources.py): 14 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/SOURCE_MANIFEST.json)
- [evidence/census.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/evidence/census.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/evidence/lean.json)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/.gitignore)
- [lean/EngineClass.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/EngineClass.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/Inventory.lean)
- [lean/Magnification.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/Magnification.lean)
- [lean/Restart.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/Restart.lean)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/lean/lean-toolchain)
- [magnification.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/magnification.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/run.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_evidence.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_lean_gate.py)
- [tests/test_magnification.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_magnification.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/tests/test_sources.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/magnification/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
