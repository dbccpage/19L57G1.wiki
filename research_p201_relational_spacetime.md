# Research reference: p201_relational_spacetime

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 6 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p201_relational_spacetime/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/README.md):

> This package formalizes and verifies relational quantities, typed dimensions, unit covariance, dimensionless ratio invariance, future-test equivalence congruence, and embedded relational clock synchronization with exact rational rates in Q.
>
> - `relational_spacetime.py`: Python implementation of relational quantities, calibration rescaling, dimensionless invariants, future trajectory congruence, and embedded clocks.
> - `tests/test_relational_spacetime.py`: Unit test suite covering unit covariance, ratio invariance, cross-dimension refusal, future-test congruence, and clock gear ratios.
> - `lean/RelationalSpacetime.lean`: 100% constructive core Lean 4 formalization proving ratio invariance under unit rescaling, dimension disjointness, future-test equivalence congruence, and exact clock synchronization.
> - `lean/Inventory.lean`: Census and axiom verification confirming `{propext, Quot.sound}` bounds.
> - `verify.py`: Top-level verification harness executing source hygiene, pytest, lake build, and axiom audits.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/verify.py) | Verification harness for Target P201/P202 Relational Dimensions & Clocks. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/verify_sources.py) | Source verification for research/p201_relational_spacetime. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/CLAIMS.md): Claims Ledger: Target P201 / P202 (Relational Dimensions, Calibration & Causal Relational Clocks); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/README.md): Target P201 / P202: Relational Dimensions, Calibration & Causal Relational Clocks; Components; Running Verification

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [relational_spacetime.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/relational_spacetime.py) | Target P201 / P202: Relational Dimensions, Calibration & Causal Relational Clocks. Names: Result, PhysicalDimension, CalibrationStandard, RelationalQuantity, compute_dimensionless_ratio, ClockSubsystem, RelationalState, step_relational, future_trajectory, are_future_equivalent, measure_relative_clock_rate, verify_p201_p202_invariants |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/lean/Inventory.lean)
- [lean/RelationalSpacetime.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/lean/RelationalSpacetime.lean)

## Test source map

- [tests/test_relational_spacetime.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/tests/test_relational_spacetime.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/evidence/receipt.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/lean/Inventory.lean)
- [lean/RelationalSpacetime.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/lean/RelationalSpacetime.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/pyproject.toml)
- [relational_spacetime.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/relational_spacetime.py)
- [tests/test_relational_spacetime.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/tests/test_relational_spacetime.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p201_relational_spacetime/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
