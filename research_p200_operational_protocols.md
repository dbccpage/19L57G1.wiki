# Research reference: p200_operational_protocols

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 10 / 5 |
| Test files / statically named test definitions | 4 / 23 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p200_operational_protocols/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/README.md):

> This research package formalizes operational protocols and embedded observers within the process carrier substrate under Requirement R4 (Target P200). It establishes constructive Lean 4 formalizations and verified Python simulation suites for:
>
> 1. Operational protocols: preparations (initializing state regions), interventions (local perturbations), records (persistent memory marks), comparisons (coincidence evaluators), and measurement instruments embedded within the carrier.
> 2. Readout-to-step commutation: on non-disturbing sectors with mutually disjoint carrier footprints, embedded readout commutes with autonomous process state transitions: $\text{Readout} \circ \text{Step} = \text{Step} \circ \text{Readout}$.
> 3. Disturbance detection and explicit pricing: when an embedded instrument modifies the target locus, operational commutation fails in general on unpriced state coordinates, and the disturbance is explicitly recorded in diagnostic registers.
> 4. Duplicate embedded observers: observers located at distinct carrier loci related by presentation symmetries (locus swap involution and coordinate translation) show recorded inter-observer agreement on symmetric preparations.
> 5. Spacelike non-signaling: local interventions at Locus 1 do not perturb the marginal readout distribution at Locus 2 prior to relational step propagation through mediating channels.
>
> AuthorityEffect: None.
> Axiom Scope: Constructive core Lean 4; `#print axioms` strictly contained in `{propext, Quot.sound}`; zero `Classical.choice`; zero `mathlib`.
>
> ---
>
> The substrate consists of six discrete coordinates:
>
> - $L_1$: Target physical subsystem 1
> - $L_2$: Target physical subsystem 2
> - $M$: Shared coupling channel / mediating register
> - $R_1$: Embedded memory record register for Observer 1
> - $R_2$: Embedded memory record register for Observer 2
> - $DIST$: Disturbance diagnostic register

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/verify.py) | Verification and governance harness for Requirement R4 (Target P200 Operational Protocols). |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/verify_sources.py) | Source verification for research/p200_operational_protocols. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/CLAIMS.md): Claims Ledger: Operational Protocols & Embedded Observers (Target P200); CL-P200-01: Multi-Locus Operational Carrier and Protocol Stages; CL-P200-02: Non-Disturbing Readout Commutation and Disturbance Detection; CL-P200-03: Presentation Symmetries, Equivariance, and Inter-Observer Agreement; CL-P200-04: Spacelike Non-Signaling and Marginal Readout
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/README.md): P200: Operational Protocols & Embedded Observers; Overview; Architecture; 1. Multi-Locus Process Carrier; 2. Operational Protocol Stages

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/commutation.py) | Readout-to-step commutation on non-disturbing sectors. Names: ProcessStep, is_non_disturbing_sector, check_commutation, sweep_commutation, step_l1, step_m, create_step_l1, DisturbanceReceipt, evaluate_disturbance_pricing, replay_protocol_sequence, replay_commutation_witness |
| [embedded_observer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/embedded_observer.py) | Duplicate embedded observers related by presentation symmetries. Names: EmbeddedObserver, swap_symmetry, translate_symmetry, is_symmetric_state, create_duplicate_observers, run_joint_protocol, check_inter_observer_agreement, check_equivariance |
| [non_signaling.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/non_signaling.py) | Proof and simulation of spacelike-separated non-signaling. Names: compute_marginal_r2_distribution, total_variation_distance, NonSignalingReport, verify_spacelike_non_signaling, simulate_correlated_pair_protocol, simulate_causal_propagation_contrast |
| [protocol.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/protocol.py) | Operational protocols embedded within the process carrier. Names: Locus, CapacityBounds, CarrierState, Footprint, prepare_product, prepare_symmetric, intervene_l1, intervene_l2, intervene_m, record_1, record_2, coincidence_evaluator, record_distance, MeasurementInstrument, create_non_disturbing_readout, non_disturbing_readout_1, non_disturbing_readout_2, disturbing_readout_1, proj_1, proj_2, marginal_2 |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Commutation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Commutation.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Inventory.lean)
- [lean/NonSignaling.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/NonSignaling.lean)
- [lean/Observers.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Observers.lean)
- [lean/Protocol.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Protocol.lean)

## Test source map

- [tests/test_commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_commutation.py): 5 statically named test definitions.
- [tests/test_duplicate_observers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_duplicate_observers.py): 6 statically named test definitions.
- [tests/test_non_signaling.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_non_signaling.py): 4 statically named test definitions.
- [tests/test_protocol.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_protocol.py): 8 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/SOURCE_MANIFEST.json)
- [commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/commutation.py)
- [embedded_observer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/embedded_observer.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/evidence/receipt.json)
- [lean/Commutation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Commutation.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Inventory.lean)
- [lean/NonSignaling.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/NonSignaling.lean)
- [lean/Observers.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Observers.lean)
- [lean/Protocol.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/Protocol.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/lean/lean-toolchain)
- [non_signaling.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/non_signaling.py)
- [protocol.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/protocol.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/pyproject.toml)
- [tests/test_commutation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_commutation.py)
- [tests/test_duplicate_observers.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_duplicate_observers.py)
- [tests/test_non_signaling.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_non_signaling.py)
- [tests/test_protocol.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/tests/test_protocol.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p200_operational_protocols/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
