# Research reference: g018_self_hosting

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 24 |
| Python / Lean source files | 10 / 5 |
| Test files / statically named test definitions | 4 / 22 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/g018_self_hosting/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/README.md):

> Target G018 formalizes an internalized finite simulator, step correctness,
> reflection fuel bounds, and conditional Boolean diagonal lemmas for deterministic transition systems
> represented within the object carrier.
>
> The investigation addresses whether an execution engine's own operational stepping rule
> can be faithfully tracked inside the carrier state space without external host oracles
> or metatheoretic loop counters, and establishes the finite capacity limits bounding self-evaluation.
>
> Transitions are deterministic edges mapping `(curr_state, read_sym)` to `(next_state, write_sym, move_cursor, halt)`.
> Flat carrier serialization tags each component with unique identifiers, enabling bidirectional serialization.
>
> Single-step simulation correctness is established:
> $$\text{Step}_{\text{carrier}}(\text{simEmbed}(\text{spec}, s, \text{fuel})) = \text{simEmbed}(\text{spec}, \text{stepMachine}(\text{spec}, s), \text{fuel} - 1)$$
>
> Micro-step internal simulation demonstrates step-equivalence at $k = 4$ micro-cycles per guest step:
> $$\text{Step}_{\text{micro}}^4(\text{Sim}(S)) = \text{Sim}(\text{step}(S))$$

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/verify.py) | Master Verification Script for G018 Self-Hosting. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/verify_sources.py) | Source verification for research/g018_self_hosting. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/CLAIMS.md): Claims Ledger: G018 Self-Hosting, Internal Simulation & Reflection Boundary; Claims Summary Table; Detailed Claim Specifications; CL-G018-01: Carrier Representation & Transitions; CL-G018-02: Internalized Step-Simulation Correctness
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/README.md): G018 Self-Hosting, Internal Simulation & Reflection Boundary; 1. Overview; 2. Core Components; 2.1 Carrier Representation ('carrier_repr.py', 'CarrierRepr.lean'); 2.2 Internalized Simulator ('simulator.py', 'Simulator.lean')

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [carrier_repr.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/carrier_repr.py) | Object carrier representation for G018 Self-Hosting. Names: CarrierEncodingError, Transition, MachineSpec, MachineState, encode_carrier, decode_carrier, step_direct, run_direct |
| [diagonal_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/diagonal_obstruction.py) | Finite same-code counterexamples for selected predictor functions. Names: DiagonalRefutation, make_looping_machine, make_halting_machine, make_delayed_halting_machine, make_unreachable_halt_machine, build_diagonal_machine_for_prediction, evaluate_diagonal_obstruction, predictor_always_halt, predictor_never_halt, make_bounded_step_predictor, predictor_has_halt_transition, sweep_candidate_predictors |
| [reflection_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/reflection_boundary.py) | Formalization of the reflection boundary for G018 Self-Hosting. Names: FuelExhaustionError, ReflectionResult, compute_fuel_required, decoupled_compounding_fuel, max_reflection_depth, run_reflection_tower, CapacityCollisionWitness, find_pigeonhole_collision |
| [simulator.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/simulator.py) | Internalized step-simulator executing within the object carrier. Names: SimState, sim_embed, sim_extract, step_internal, run_internal, MicroSimState, micro_sim_embed, micro_step_internal, micro_step_k |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/CarrierRepr.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/CarrierRepr.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/Inventory.lean)
- [lean/Obstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/Obstruction.lean)
- [lean/ReflectionBoundary.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/ReflectionBoundary.lean)
- [lean/Simulator.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/Simulator.lean)

## Test source map

- [tests/test_carrier_repr.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_carrier_repr.py): 7 statically named test definitions.
- [tests/test_diagonal_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_diagonal_obstruction.py): 5 statically named test definitions.
- [tests/test_reflection_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_reflection_boundary.py): 6 statically named test definitions.
- [tests/test_simulator.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_simulator.py): 4 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/SOURCE_MANIFEST.json)
- [carrier_repr.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/carrier_repr.py)
- [diagonal_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/diagonal_obstruction.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/evidence/receipt.json)
- [lean/CarrierRepr.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/CarrierRepr.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/Inventory.lean)
- [lean/Obstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/Obstruction.lean)
- [lean/ReflectionBoundary.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/ReflectionBoundary.lean)
- [lean/Simulator.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/Simulator.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/pyproject.toml)
- [reflection_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/reflection_boundary.py)
- [simulator.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/simulator.py)
- [tests/test_carrier_repr.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_carrier_repr.py)
- [tests/test_diagonal_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_diagonal_obstruction.py)
- [tests/test_reflection_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_reflection_boundary.py)
- [tests/test_simulator.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/tests/test_simulator.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g018_self_hosting/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
