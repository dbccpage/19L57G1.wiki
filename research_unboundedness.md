# Research reference: unboundedness

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 7 / 9 |
| Test files / statically named test definitions | 3 / 25 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/unboundedness/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/README.md):

> AuthorityEffect: None. Outside the sealed derivation; consumes it read-only.
>
> This research package investigates the unboundedness question for the mu2
> quotient tree (Target 1; paper section 12, line 800, tagged `[unresolved — kind (d)]`).
>
> The investigation addresses:
>
> 1. Whether for each n in Nat, there exists a regime reachable at depth >= n in
>    the mu2 quotient tree with data count >= n, or an obstruction / collapse depth.
> 2. The grow-grow-mark block construction (`runHist_replays`, `runState_data`)
>    in `research/ignition`, which operates under permissive `XStep`.
> 3. The structural gap between permissive `XStep` and the engine's
>    minimum-response driver under measure `mu2`.
> 4. Formal Lean 4 theorems in `research/unboundedness/lean/Unboundedness.lean`
>    and computational verification in `unboundedness.py`.
>
> 5. **What it supports**:
>    - Supports that the Python driver under mu2 with supply enabled was observed
>      to depth 50 with data 17 on both readings.
>    - Supports that every `EngineDriver` transition refines `XStep`.
>    - Supports that `(data, len(reqs))` is strictly monotonic, ruling out state repetition.
>    - Supports that `markDelta` is non-minimal under `mu2` once an arity-1 form exists.
>    - Supports that separation costs satisfy a stratified floor: $\ge 2$ at genesis, $\ge 1$ post-genesis.
>    - Supports that a `ClosedRun` without supply is bounded under stated side conditions.
>    - Supports that `Thread c` for $c \ge 2$ is not `Nat`-enumerable.
> 6. **What it does not support**:
>    - Does not establish real connected interval $[0, 1]$ or circle $S^1$ manifold geometry (refused without explicit quotients).
>    - Does not establish endogenous carrier unboundedness in closed systems without external supply.
>    - Does not eliminate the reading underdetermination between L and F.
>    - Does not prove a Lean theorem that `EngineDriver` paths are unbounded, nor cardinality $2^{\aleph_0}$.
> 7. **Narrowest defensible claim**:
>    Closed runs without supply halt. With `supply = true` handed in from
>    outside, the Python driver under mu2 was observed to a finite tested depth;
>    Lean proves unbounded data only for a prescribed `XStep` block. `Thread c`
>    is non-enumerable because it is defined as `Nat → Fin c`. An earlier
>    sentence here claimed infinite driver trajectories and a complete
>    ultrametric space of cardinality $2^{\aleph_0}$. That is WITHDRAWN.
> 8. **Next test needed**:
>    Evaluate whether quotient branch fan widths remain uniformly bounded or grow with
>    carrier size across deeper layers.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/verify_sources.py) | Read-only custody checks for the sealed inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/CLAIMS.md): Claims: Unboundedness of the mu2 Quotient Tree; Four-Point Claim Evaluation
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/README.md): Unboundedness of the mu2 Quotient Tree and Engine Driver Analysis; 1. Scope and Objective; 2. Key Findings; (a) Permissive XStep Unboundedness (Lean 4); (b) The Gap Between XStep and the Engine Driver under mu2
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/STATUS.md): Unboundedness Status; Terminal verdict; What is proved; What remains open; Verification record

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/reader.py) | A reader that reads the retained record beside the active datum. Names: Recorded, nops, ctrl_form, rstep, events_r, encode_r, rprogram, previous, present, renabled, renabled_at, record_reader, rsuccessors, rinit |
| [unboundedness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/unboundedness.py) | Computational evidence for Target 1: Unboundedness of the mu2 quotient tree. Names: run_driver_trajectory, verify_xstep_gap, verify_closed_system_termination, main |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ClosedFixpoint.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/ClosedFixpoint.lean)
- [lean/Continuum.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Continuum.lean)
- [lean/CostFloor.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/CostFloor.lean)
- [lean/Driver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Driver.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Inventory.lean)
- [lean/Metric.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Metric.lean)
- [lean/Reader.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Reader.lean)
- [lean/TwoLociSystem.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/TwoLociSystem.lean)
- [lean/Unboundedness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Unboundedness.lean)

## Test source map

- [tests/test_reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/tests/test_reader.py): 5 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/tests/test_sources.py): 16 statically named test definitions.
- [tests/test_unboundedness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/tests/test_unboundedness.py): 4 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/STATUS.md)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/evidence/lean.json)
- [lean/ClosedFixpoint.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/ClosedFixpoint.lean)
- [lean/Continuum.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Continuum.lean)
- [lean/CostFloor.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/CostFloor.lean)
- [lean/Driver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Driver.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Inventory.lean)
- [lean/Metric.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Metric.lean)
- [lean/Reader.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Reader.lean)
- [lean/TwoLociSystem.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/TwoLociSystem.lean)
- [lean/Unboundedness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/Unboundedness.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/lean/lean-toolchain)
- [reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/reader.py)
- [tests/test_reader.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/tests/test_reader.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/tests/test_sources.py)
- [tests/test_unboundedness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/tests/test_unboundedness.py)
- [unboundedness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/unboundedness.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/unboundedness/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
