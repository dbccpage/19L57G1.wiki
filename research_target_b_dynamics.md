# Research reference: target_b_dynamics

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 10 / 5 |
| Test files / statically named test definitions | 4 / 28 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/target_b_dynamics/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/README.md):

> Target B establishes the mathematical and operational transition from discrete, finite step execution to inverse systems of finite observation scales, bijective thread spaces, commuting dynamics squares, topological non-density via chain functionality, and quantitative rational limiting bounds on cyclic programs.
>
> ---
>
> ---

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/verify.py) | Verification and governance harness for Target B (Coherent Observation Scales & Dynamics). |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/verify_sources.py) | Source verification for research/target_b_dynamics. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/CLAIMS.md): Scoped Claims Ledger: Target B (Coherent Observation Scales & Dynamics); Artifact Summaries (Claim Hygiene Discipline); 1. The Abstract Inverse System ('limits.py', 'Limits.lean'); 2. Step-Scale Observations ('observe.py', 'Observe.lean'); 3. Commuting Dynamics Square ('commute.py', 'Commute.lean')
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/README.md): Target B: Coherent Observation Scales & Dynamics; 1. Overview and Mathematical Architecture; 1.1 The Abstract Inverse System ('limits.py', 'Limits.lean'); 1.2 Step-Scale Observations & Target A Process ('observe.py', 'Observe.lean'); 1.3 The Commuting Dynamics Square ('commute.py', 'Commute.lean')

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [bounds.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/bounds.py) | Quantitative rational frequency bounds on cycle programs and chain functionality showing topological non-density in this setting. Names: CompletionRefusal, cyc_step, cyc_tape, zeros, zeros_closed_form, verify_zeros_bounds, rational_frequency, rational_frequency_error, verify_rational_error_bound, precision_budget, pairs_of, is_functional, is_chain, verify_twist_tape_not_functional, run_cycle_program, refuse_continuum_completion, refuse_circle_quotient, refuse_dyadic_quotient |
| [commute.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/commute.py) | Commuting dynamics square and fuel-independence across observation scales. Names: step_stage, verify_stage_commuting_square, step_thread, verify_thread_step_compatibility, verify_thread_sequence_commute, bond_trace, step_trace, verify_trace_commuting_square, verify_iter_next_commute, fuel_exhaustion_commute_obstruction |
| [limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/limits.py) | Finite observation scale maps via prefix projections and compatible thread spaces. Names: LimitsError, bond, compatible, eventually_compatible, of_seq, to_seq, roundtrip_to_of_seq, roundtrip_of_to_seq, eventual, ebond, ecompatible, eof_seq, eto_seq, restrict_even, shift_not_local_witness, twin_lo, twin_hi, twins_differ_at_scale_one |
| [observe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/observe.py) | Step-scale observations and prefix compatibility tracking Target A execution traces. Names: Terminal, State, lookup, enabled_at, fire, step_det, next_state, iterate, obs, obs_trace, is_prefix, verify_prefix_compatibility, verify_fuel_independence, lost_fuel_witness, make_cycle_graph |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Commute.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Commute.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Inventory.lean)
- [lean/Limits.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Limits.lean)
- [lean/Observe.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Observe.lean)
- [lean/RationalBounds.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/RationalBounds.lean)

## Test source map

- [tests/test_bounds.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_bounds.py): 5 statically named test definitions.
- [tests/test_commute.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_commute.py): 5 statically named test definitions.
- [tests/test_limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_limits.py): 9 statically named test definitions.
- [tests/test_observe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_observe.py): 9 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/SOURCE_MANIFEST.json)
- [bounds.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/bounds.py)
- [commute.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/commute.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/evidence/receipt.json)
- [lean/Commute.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Commute.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Inventory.lean)
- [lean/Limits.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Limits.lean)
- [lean/Observe.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/Observe.lean)
- [lean/RationalBounds.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/RationalBounds.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/lean/lean-toolchain)
- [limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/limits.py)
- [observe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/observe.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/pyproject.toml)
- [tests/test_bounds.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_bounds.py)
- [tests/test_commute.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_commute.py)
- [tests/test_limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_limits.py)
- [tests/test_observe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/tests/test_observe.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/target_b_dynamics/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
