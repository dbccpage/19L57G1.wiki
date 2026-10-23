# Research reference: observer_visibility

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 12 / 2 |
| Test files / statically named test definitions | 3 / 53 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/observer_visibility/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/STATUS.md):

> AuthorityEffect: None.  This tree proposes nothing for the sealed
> derivation and amends nothing under `prompt/`, `paper/`, `code/`,
> `lean4/Derivation/`, or `artifacts/`.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_decide.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/run_decide.py) | Write receipts/decide.json deterministically. |
| [run_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/run_pricing.py) | Write receipts/pricing.json. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/verify_lean.py) | Build this tree's Lean package and audit the axiom reports it prints. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/verify_pins.py) | Verify the observer-visibility tree's source manifest against the repository. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/CLAIM_LEDGER.md): Claim ledger -- observer visibility
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/STATUS.md): Observer visibility: passivity, kernel cover, necessity of joint-kernel triviality; Predictions (registered before computation); Results; OV3 scaling -- predictions, written before the computation ran; OV3 scaling -- results, written after the run

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [decide.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/decide.py) | OV5 decision: sound iff im(D) meets the joint-kernel product only at 0. Names: flatten, unflatten, support, watch_matrix, coboundary_matrix, rref, nullspace, matvec, scale_to_int, decide, min_unsound_on_box, brute, patch3_watch, extra_watch_kills_kernel, decide_trivial_kernels |
| [diagram.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/diagram.py) | Finite diagrams, coboundary mass, observers, joint kernels. Names: vadd, vneg, nu, cob, mass, coord, joint_ker_member, patch3_section, patch3_scale_section, j_coord, kills, all_green |
| [dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/dual.py) | OV8: dual certificate.  \|y\| bounded, annihilating All-Green coboundaries. Names: pairing, certifies |
| [gap.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/gap.py) | OV7: I - max J = edge_loss + fragment, both nonnegative. Names: observed, edge_loss, fragment, gap, observer_j, max_observer_j, gap_from_observers |
| [pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/pricing.py) | OV6: chord-square Phi on Z_N, N in {2,3,4}. Names: coboundary, flux, phi, table, report |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ObserverVisibility.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/ObserverVisibility.lean)
- [lean/ObserverVisibility/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/ObserverVisibility/AxiomReport.lean)

## Test source map

- [test_decide.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/test_decide.py): 17 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/test_forbidden.py): 9 statically named test definitions.
- [test_observer_visibility.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/test_observer_visibility.py): 27 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/CLAIM_LEDGER.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/STATUS.md)
- [decide.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/decide.py)
- [diagram.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/diagram.py)
- [dual.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/dual.py)
- [gap.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/gap.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/.gitignore)
- [lean/ObserverVisibility.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/ObserverVisibility.lean)
- [lean/ObserverVisibility/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/ObserverVisibility/AxiomReport.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/lean/lean-toolchain)
- [pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/pricing.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/pyproject.toml)
- [receipts/decide.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/receipts/decide.json)
- [receipts/pricing.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/receipts/pricing.json)
- [run_decide.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/run_decide.py)
- [run_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/run_pricing.py)
- [test_decide.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/test_decide.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/test_forbidden.py)
- [test_observer_visibility.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/test_observer_visibility.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/observer_visibility/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
