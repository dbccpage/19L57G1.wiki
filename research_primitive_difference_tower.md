# Research reference: primitive_difference_tower

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 35 |
| Python / Lean source files | 18 / 3 |
| Test files / statically named test definitions | 8 / 56 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/primitive_difference_tower/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/STATUS.md):

> This tree is an explicitly non-sealed research surface inside this
> repository.  It must not modify or regenerate anything under `prompt/`,
> `paper/`, `code/`, `lean4/Derivation/`, or `artifacts/`.
>
> The source modules named in `SOURCE_MANIFEST.json` are read-only inputs.
> Their definitions and proved statements may be used only through an explicit
> source entry; no unlisted repository material, network material, or prior
> report is an input.
>
> Compare the pinned source boundary with a separate declared finite fixture.
> The question is whether an arbitrary native stage alone supplies a replayable
> successor, a presentation-stable uniqueness rule, a usable descent, and a
> connected trace.  A missing, tied, or admission-dependent step is a boundary
> result, not an implicit continuation.
>
> - A read-only source module is not evidence that its inputs were derived here.
> - A pointwise extension/closure family is not yet a replayable trace.
> - The local Python and Lean fixtures are not formal instances of
>   `Derivation.DiffInterface.Stage`, and no bridge to that native type is
>   constructed.
> - A descent defined only by retaining a certified parent record is not a
>   canonical descent for arbitrary larger states or maps.
> - The local map laws are identity/composition laws for declared functions;
>   this tree does not declare a category, a functor object, an adjunction, or a
>   uniqueness quotient under presentation maps.
> - The bounded checks in this tree never establish an unbounded tower by
>   themselves.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_finite_tower.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/run_finite_tower.py) | Command-line writer for the finite replay/lift/descent report. |
| [run_symmetry_obstruction_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/run_symmetry_obstruction_bridge.py) | Command-line writer for the finite symmetry--obstruction--repair report. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/verify_lean.py) | Build the explicit Lean axiom-report target and audit what it prints. |
| [verify_manifest.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/verify_manifest.py) | Verify the source pin, the protected-path boundary, and the receipts. |

## Reports, assumptions, claims, and operating notes

- [BRIDGE_PROGRAM.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/BRIDGE_PROGRAM.md): Five-goal symmetry--obstruction--repair bridge; Scope; Goals; B1 contract; B2 selection boundary
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/CLAIM_LEDGER.md): Claim Ledger; Exact conclusion
- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/FINDINGS.md): Finite Lift/Descent Assessment; Result; Pinned source boundary; Separate declared fixture; Finite receipt and candidate boundary
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/STATUS.md): Primitive-Difference Up/Down Investigation; Boundary; Question; Current nonclaims; Assessed result

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [bridge_contract.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/bridge_contract.py) | Finite, provenance-explicit data for the symmetry--obstruction bridge. Names: Origin, Provenance, binary_vector, Involution, FiniteRepairMap, BridgeContract, two_coordinate_contract |
| [continuation_trilemma.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/continuation_trilemma.py) | The finite continuation grammar after a non-fixed residual orbit. Names: ContinuationMode, AnchoredContinuation, RetainedOrbitContinuation, RefusedContinuation, retained_orbit_continuation, refused_continuation, declared_continuations, selected_singleton, is_swap_stable |
| [equivariant_selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/equivariant_selection.py) | Finite selection facts for the displayed non-fixed residual orbit. Names: residual_singleton_choices, is_equivariant_singleton_choice, no_equivariant_residual_singleton_choice, AnchoredSingletonChoice, anchored_singleton_choice |
| [finite_tower.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/finite_tower.py) | A finite, replayable lift/descent test model. Names: CandidateKind, Disposition, make_edge, normalize_edges, Event, Stage, Lift, ReplayInvariant, Candidate, SymmetryWitness, genesis, state_key, trace_key, active_measure, fresh_label, up, down, descent_rejects, structural_descent, closure, replay, replay_invariant, build_tower, active_endpoints, aggregate_effect, degree_profile, candidate_grammar, retained_ties, apply_permutation, symmetric_single_pair_failure, no_swap_stable_single_pair_choice, negative_single_pair_candidate, model_report, render_report, write_report |
| [repair_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/repair_obstruction.py) | Finite certificates for a residual outside a declared repair image. Names: DeclaredRepairObstruction, certify_declared_repair_obstruction |
| [symmetry_obstruction_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/symmetry_obstruction_bridge.py) | Deterministic report for the finite symmetry--obstruction--repair bridge. Names: displayed_anchor_imports, bridge_report, render_bridge_report, bridge_report_sha256, verify_bridge_report, write_bridge_report |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/PrimitiveDifferenceTower.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/PrimitiveDifferenceTower.lean)
- [lean/PrimitiveDifferenceTower/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/PrimitiveDifferenceTower/AxiomReport.lean)
- [lean/PrimitiveDifferenceTower/SymmetryObstructionBridge.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/PrimitiveDifferenceTower/SymmetryObstructionBridge.lean)

## Test source map

- [test_bridge_contract.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_bridge_contract.py): 5 statically named test definitions.
- [test_continuation_trilemma.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_continuation_trilemma.py): 4 statically named test definitions.
- [test_equivariant_selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_equivariant_selection.py): 5 statically named test definitions.
- [test_finite_tower.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_finite_tower.py): 10 statically named test definitions.
- [test_repair_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_repair_obstruction.py): 3 statically named test definitions.
- [test_symmetry_obstruction_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_symmetry_obstruction_bridge.py): 5 statically named test definitions.
- [test_verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_verify_lean.py): 6 statically named test definitions.
- [test_verify_manifest.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_verify_manifest.py): 18 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/.gitignore)
- [BRIDGE_PROGRAM.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/BRIDGE_PROGRAM.md)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/CLAIM_LEDGER.md)
- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/FINDINGS.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/STATUS.md)
- [bridge_contract.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/bridge_contract.py)
- [continuation_trilemma.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/continuation_trilemma.py)
- [equivariant_selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/equivariant_selection.py)
- [finite_tower.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/finite_tower.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/.gitignore)
- [lean/PrimitiveDifferenceTower.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/PrimitiveDifferenceTower.lean)
- [lean/PrimitiveDifferenceTower/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/PrimitiveDifferenceTower/AxiomReport.lean)
- [lean/PrimitiveDifferenceTower/SymmetryObstructionBridge.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/PrimitiveDifferenceTower/SymmetryObstructionBridge.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/pyproject.toml)
- [receipts/finite_tower_0_15.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/receipts/finite_tower_0_15.json)
- [receipts/symmetry_obstruction_bridge.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/receipts/symmetry_obstruction_bridge.json)
- [repair_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/repair_obstruction.py)
- [run_finite_tower.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/run_finite_tower.py)
- [run_symmetry_obstruction_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/run_symmetry_obstruction_bridge.py)
- [symmetry_obstruction_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/symmetry_obstruction_bridge.py)
- [test_bridge_contract.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_bridge_contract.py)
- [test_continuation_trilemma.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_continuation_trilemma.py)
- [test_equivariant_selection.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_equivariant_selection.py)
- [test_finite_tower.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_finite_tower.py)
- [test_repair_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_repair_obstruction.py)
- [test_symmetry_obstruction_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_symmetry_obstruction_bridge.py)
- [test_verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_verify_lean.py)
- [test_verify_manifest.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/test_verify_manifest.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/verify_lean.py)
- [verify_manifest.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/primitive_difference_tower/verify_manifest.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
