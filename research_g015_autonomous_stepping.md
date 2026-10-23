# Research reference: g015_autonomous_stepping

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 5 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/g015_autonomous_stepping/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/README.md):

> This package formalizes and verifies demand lifecycle management, first-demand index selection, autonomous endogenous stepping without host oracles, prohibition of spontaneous demand from inert histories, and finite saturation with exact resource accounting.
>
> - `stepping.py`: Python engine for demand records, priority selection, autonomous transitions, and saturation loops.
> - `tests/test_stepping.py`: Unit test suite covering priority selection, tie-breaking, stepping transitions, quiescence, inert histories, and refusals.
> - `lean/AutonomousStepping.lean`: 100% constructive core Lean 4 formalization of demand stepping, refusal state preservation, resource conservation, and finite saturation.
> - `lean/Inventory.lean`: Census and axiom verification confirming `{propext, Quot.sound}` bounds.
> - `verify.py`: Top-level verification harness executing source hygiene, pytest, lake build, and axiom audits.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/verify.py) | Verification harness for Target G015/G017 Autonomous Stepping & Demand Dynamics. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/verify_sources.py) | Source verification for research/g015_autonomous_stepping. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/CLAIMS.md): Claims Ledger: Target G015 / G017 (First-Demand, Invocation Bridge & Autonomous Stepping); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/README.md): Target G015 / G017: First-Demand, Invocation Bridge & Autonomous Stepping; Components; Running Verification

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [stepping.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/stepping.py) | Target G015 / G017: First-Demand, Invocation Bridge & Autonomous Endogenous Stepping. Names: Result, DemandStatus, Demand, CarrierState, StepOutcome, select_first_demand, step_autonomous, run_to_saturation |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/AutonomousStepping.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/lean/AutonomousStepping.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/lean/Inventory.lean)

## Test source map

- [tests/test_stepping.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/tests/test_stepping.py): 5 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/evidence/receipt.json)
- [lean/AutonomousStepping.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/lean/AutonomousStepping.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/pyproject.toml)
- [stepping.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/stepping.py)
- [tests/test_stepping.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/tests/test_stepping.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g015_autonomous_stepping/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
