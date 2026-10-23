# Research reference: target_a_execution

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 11 / 4 |
| Test files / statically named test definitions | 5 / 46 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/target_a_execution/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/README.md):

> Target A establishes an autonomous, data-driven execution substrate where encoded program graphs drive a stepwise interpreter directly from stored carrier instances without consulting unencoded host operation functions (`F.ops`).
>
> The substrate operates across both a Python reference mirror and a constructive formalization in Lean 4 (`#print axioms ⊆ {propext, Quot.sound}`, zero `Classical.choice`, zero `mathlib`).
>
> The implementation consists of four primary modules, a comprehensive test battery, and a constructive Lean 4 formal package:
>
> 1. `control.py`:
>    - Enablement encoded directly as graph data using reflexive self-instances `(3 + nops + k, (x, x))`.
>    - Data-driven control execution maintaining `State(graph, nops, active, tape, clock, fuel)`.
>    - Explicit refusal to select on non-deterministic forks: when two or more operations are enabled, the interpreter stops with `Terminal.BRANCH`.
>    - Successor family enumeration (`successors`) exposing all candidate branches for relational analysis without arbitrary choice.
>    - Monotonic resource accounting: clock ticks by +1 on each applied operation; fuel is spent monotonically by -1.
>
> 2. `branch.py`:
>    - Control-Flow Graphs (CFG) and indirect jump tables represented directly as graph data.
>    - Sequential steps: `(FORM_CFG_STEP, (pc, next_pc))`.
>    - Conditional branches: `(FORM_CFG_BRANCH, (pc, cond_val, target_pc))`.
>    - Jump tables: `(FORM_JUMP_TABLE, (table_id, index, target_pc))`.
>    - Indirect jumps: `(FORM_CFG_INDIRECT, (pc, table_id))`.
>    - Enforces branch non-selection: if multiple branch targets match the current data, `step_cfg` yields `Terminal.BRANCH`.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/runner.py) | Fixed graph interpreter reading encoded instructions from graph edges. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/verify.py) | Verification and governance harness for Target A (Represented Execution Substrate). |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/verify_sources.py) | Source verification for research/target_a_execution. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/CLAIMS.md): Claims Ledger: Target A (Represented Execution Substrate); 1. Inventory of Claims; CL-TA-01: Graph-Reading Edge Lookup; CL-TA-02: Word Machine Stepwise Composition; CL-TA-03: Deterministic Step Characterization
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/README.md): Target A: Represented Execution Substrate; 1. Overview; 2. Architecture & Components; Python Modules; Lean 4 Constructive Package ('lean/')

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [branch.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/branch.py) | Control-Flow Graph (CFG) branching and jump tables represented directly as graph data. Names: CFGState, CFGBuilder, resolve_jump_table_target, get_cfg_transitions, get_cfg_successors, step_cfg, run_cfg, init_cfg |
| [control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/control.py) | Data-dependent control and execution driven by encoded graph instances. Names: State, Controlled, nops, ctrl_form, build_program, encode_c, enabled, enabled_at, fire, successors, ctrl_reader, step_det, run_det, run, init, trace |
| [memory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/memory.py) | Retained internal records [p, x] and depth-2 ternary forms [b, p, x]. Names: previous, renabled, renabled_at, record_reader, rstep_det, rrun_det, build_record_program, before, r2enabled, r2enabled_at, depth_reader, r2step_det, r2run_det, build_depth2_program, windows, functional |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Branch.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Branch.lean)
- [lean/Execution.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Execution.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Inventory.lean)
- [lean/Memory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Memory.lean)

## Test source map

- [tests/test_branching.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_branching.py): 6 statically named test definitions.
- [tests/test_control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_control.py): 10 statically named test definitions.
- [tests/test_memory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_memory.py): 5 statically named test definitions.
- [tests/test_protection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_protection.py): 16 statically named test definitions.
- [tests/test_runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_runner.py): 9 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/SOURCE_MANIFEST.json)
- [branch.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/branch.py)
- [control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/control.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/evidence/receipt.json)
- [lean/Branch.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Branch.lean)
- [lean/Execution.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Execution.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Inventory.lean)
- [lean/Memory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/Memory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/lean/lean-toolchain)
- [memory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/memory.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/pyproject.toml)
- [runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/runner.py)
- [tests/test_branching.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_branching.py)
- [tests/test_control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_control.py)
- [tests/test_memory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_memory.py)
- [tests/test_protection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_protection.py)
- [tests/test_runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/tests/test_runner.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_a_execution/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
