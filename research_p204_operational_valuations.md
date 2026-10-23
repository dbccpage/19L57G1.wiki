# Research reference: p204_operational_valuations

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 27 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p204_operational_valuations/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/README.md):

> The operational framework represents:
>
> 1. Finite discrete outcome spaces $\Omega$.
> 2. Operational states as exact rational probability valuations $s: \Omega \to \mathbb{Q} \cap [0, 1]$ satisfying $\sum_{\omega \in \Omega} s(\omega) = 1$.
> 3. Operational effects as response functions $e: \Omega \to \mathbb{Q} \cap [0, 1]$ with unit effect $u(\omega) = 1$.
> 4. Operational valuation pairing $\langle e, s \rangle = \sum_{\omega \in \Omega} e(\omega) s(\omega)$, satisfying $\langle u, s \rangle = 1$ for all normalized states.
> 5. Convex mixtures of preparations $\sum_i p_i s_i$ and operational effects $\sum_j q_j e_j$.
> 6. Bilinearity of state-effect valuation: $\langle \sum_j q_j e_j, \sum_i p_i s_i \rangle = \sum_{j, i} q_j p_i \langle e_j, s_i \rangle$.
> 7. Distinction between classical simplex state spaces (where every state admits a unique convex decomposition into extreme indicator states) and general convex state spaces (such as the discrete 4-vertex square state space where mixed states admit non-unique convex decompositions into extreme states).
> 8. Tensor composition and operational non-signaling across bipartite cuts: for any operational partition of unity $\sum_i e_{A, i} = u_A$ on subsystem $A$ and test effect $e_B$ on subsystem $B$, the joint expectation satisfies $\sum_i \langle e_{A, i} \otimes e_B, s_{AB} \rangle = \langle u_A \otimes e_B, s_{AB} \rangle = \langle e_B, s_B \rangle$.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/verify.py) | Verification and governance harness for Target P204 Operational Valuations & Convex State Spaces. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/verify_sources.py) | Source verification for research/p204_operational_valuations. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/CLAIMS.md): Claims Ledger: Target P204 Operational Valuations & Convex State Spaces; Scope and Intent; Defensible Findings; 1. Operational Valuations and Exact Rational Arithmetic; 2. Classical Simplex Uniqueness vs General Convex Non-Uniqueness
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/README.md): Target P204: Operational Valuations & Convex State Spaces; Overview; Structure; Verification

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [valuations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/valuations.py) | Operational Valuations and Convex State Spaces (Target P204). Names: OutcomeSpace, OperationalState, OperationalEffect, evaluate, deterministic_state, convex_combination_states, convex_combination_effects, verify_bilinearity, ClassicalSimplex, SquareStateSpace, tensor_outcome_space, tensor_product_states, tensor_product_effects, marginal_state_a, marginal_state_b, verify_non_signaling_across_cut |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/lean/Inventory.lean)
- [lean/OperationalValuations.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/lean/OperationalValuations.lean)

## Test source map

- [tests/test_valuations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/tests/test_valuations.py): 27 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/evidence/receipt.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/lean/Inventory.lean)
- [lean/OperationalValuations.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/lean/OperationalValuations.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/pyproject.toml)
- [tests/test_valuations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/tests/test_valuations.py)
- [valuations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/valuations.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p204_operational_valuations/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
