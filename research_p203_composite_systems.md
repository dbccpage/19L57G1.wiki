# Research reference: p203_composite_systems

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 13 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p203_composite_systems/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/README.md):

> This research package formalizes multi-locus composite carrier networks, relational interaction graphs derived from operation footprints, and pre-spatial locality under Target P203. It establishes constructive Lean 4 formalizations and verified Python simulation suites for:
>
> 1. **Multi-Locus Composite Networks & Associativity**: Multi-locus carrier networks equipped with associative tensor-like composition:
>    $$(A \otimes B) \otimes C \cong A \otimes (B \otimes C)$$
>    along with preservation of subsystem coordinate projections.
> 2. **Pre-Spatial Interaction Graphs**: Relational topologies derived directly from represented read/write footprints without background geometric metrics. Distance between loci is defined relationally as shortest path edge step count in the interaction graph.
> 3. **Strict Operational Non-Signaling Across Bipartite Cuts**: For an arbitrary bipartite cut $L = L_A \sqcup L_B$, any local intervention $T_A$ with footprint strictly contained in $L_A$ yields exact Total Variation Distance $TVD = 0.0$ on all observables in $L_B$ prior to mediating coupling transitions.
> 4. **Negative Controls**:
>    - When an intervention footprint leaks across the cut to modify a locus in $L_B$, the marginal readout distribution shifts, yielding $TVD > 0$.
>    - When a mediating relay transition coupling $L_A$ to $L_B$ executes after an intervention, the perturbation is transmitted, yielding $TVD > 0$.
> 5. **Duplicate Embedded Observers & Automorphism Invariance**: Duplicate observers embedded at automorphism-related loci obtain identical measurement marks on symmetric preparations. Physical connectivity and relational distance metrics remain invariant under graph automorphisms without reference to external coordinate frames.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/verify.py) | Verification and governance harness for Target P203 Composite Systems & Pre-Spatial Locality. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/verify_sources.py) | Source verification for research/p203_composite_systems. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/CLAIMS.md): Claims Ledger: Composite Systems & Pre-Spatial Locality (Target P203); CL-P203-01: Multi-Locus Substrate and Associative Tensor Composition; CL-P203-02: Pre-Spatial Interaction Graphs Derived from Footprints; CL-P203-03: Strict Operational Non-Signaling Across Bipartite Cuts; CL-P203-04: Negative Controls (Leaky Footprints & Mediated Transmission)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/README.md): Target P203: Composite Systems & Pre-Spatial Locality; Overview; Architecture; 1. Multi-Locus Substrates and Associative Composition; 2. Relational Footprints & Pre-Spatial Interaction Graphs

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [composite_systems.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/composite_systems.py) | Composite Systems & Pre-Spatial Locality (Target P203). Names: CarrierState, verify_associativity_isomorphism, Transition, InteractionGraph, BipartiteCut, Observable, compute_marginal_distribution, total_variation_distance, verify_operational_non_signaling, verify_leaky_intervention_divergence, verify_mediated_coupling_divergence, DuplicateObserverPair, is_symmetric_state, verify_duplicate_observer_agreement |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/CompositeSystems.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/lean/CompositeSystems.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/lean/Inventory.lean)

## Test source map

- [tests/test_composite_systems.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/tests/test_composite_systems.py): 13 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/SOURCE_MANIFEST.json)
- [composite_systems.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/composite_systems.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/evidence/receipt.json)
- [lean/CompositeSystems.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/lean/CompositeSystems.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/pyproject.toml)
- [tests/test_composite_systems.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/tests/test_composite_systems.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p203_composite_systems/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
