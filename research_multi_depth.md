# Research reference: multi_depth

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 5 / 1 |
| Test files / statically named test definitions | 1 / 7 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/multi_depth/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/README.md):

> This directory scales depth-two retained-record enablement to an arbitrary multi-depth ladder.
>
> 1. **Formal Core Lean 4 (`lean/DepthLadder.lean`):**
>    - Implements generic `windowsOf (k : Nat) : List Nat → List (List Nat)` without ad-hoc tuple types.
>    - Defines `functional (k : Nat) (tape : List Nat) : Prop` stating that length-$(k+1)$ windows agreeing on their length-$k$ prefix must be identical.
>    - Establishes `ladder_monotonic (k : Nat) (tape : List Nat) : functional k tape → functional (k + 1) tape` constructively.
>    - Verified clean under `#print axioms` strictly contained in `{propext, Quot.sound}` (zero `Classical.choice`, zero `mathlib`).
>
> 2. **Python Mirror & Sweep Verification (`multi_depth.py`):**
>    - Implements arbitrary depth-$d$ retained-record enablement machines on arity-$(d+1)$ control forms admitted under the sealed grammar.
>    - Mirrors `windows`, `functional`, and monotonicity checks.
>    - Verified renaming invariance across 1,152 **depth-1** sweep runs (6 carrier permutations $\times$ 64 deterministic programs $\times$ 3 initial states). That figure is not a multi-depth ladder census.
>    - Implements generic witness construction `twist_tape(k)` proving strict inclusion of depth classes for $k = 1..5$.
>
> 3. **Receipts & Audits:**
>    - `verify_lean.py`: Audits that all Lean proofs compile and depend only on `{propext, Quot.sound}`.
>    - `test_multi_depth.py`: 6 unit tests covering window extraction, functionality, monotonicity, strict ladder separation, and 1,152 sweep runs.
>    - `receipts/multi_depth.json`: Pinned execution receipt.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_multi_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/run_multi_depth.py) | Runner for multi-depth ladder verification and receipt emission. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/verify_lean.py) | Build and audit Lean 4 theorems in DepthLadder.lean. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/verify_sources.py) | Source verification for research/multi_depth. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/CLAIMS.md): multi_depth: claims; CL-MULTI-DEPTH
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/README.md): Retained-Record Enablement Multi-Depth Ladder; Target 6 Deliverable; Components
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/STATUS.md): multi_depth: status

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [multi_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/multi_depth.py) | General multi-depth ladder of retained-record enablement machines. Names: windows, functional, check_monotonicity, FiniteSetting, DepthMachine, MachineState, suffix_window, step, run_machine, twist_tape, apply_permutation, rename_setting, rename_machine, run_sweep_verification |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/DepthLadder.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/lean/DepthLadder.lean)

## Test source map

- [test_multi_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/test_multi_depth.py): 7 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/STATUS.md)
- [lean/DepthLadder.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/lean/DepthLadder.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/lean/lean-toolchain)
- [multi_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/multi_depth.py)
- [receipts/multi_depth.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/receipts/multi_depth.json)
- [run_multi_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/run_multi_depth.py)
- [test_multi_depth.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/test_multi_depth.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_depth/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
