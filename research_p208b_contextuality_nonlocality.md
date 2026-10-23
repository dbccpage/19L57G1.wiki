# Research reference: p208b_contextuality_nonlocality

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 25 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p208b_contextuality_nonlocality/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/README.md):

> This research package provides a constructive, finite, exact rational treatment of:
>
> 1. **Bipartite Bell-CHSH Nonlocality**:
>    - Bipartite scenario with binary inputs $x, y \in \{0, 1\}$ and binary outcomes $a, b \in \{+1, -1\}$.
>    - Constructive derivation of the Local Hidden Variable (LHV) bound $|S| \le 2$ across all 16 deterministic local response pairs and their convex combinations.
>    - Realization of an exact rational non-local correlator achieving $S = 14/5 = 2.8 > 2$ using Pythagorean unit coordinates in $\mathbb{Q}^2$, strictly exceeding the LHV bound while satisfying the no-signaling condition and respecting the algebraic bound $\le 4$.
> 2. **Cabello 18-Ray Contextuality Configuration**:
>    - Discrete set of 18 rays in $\mathbb{Q}^4$ with coordinates in $\{-1, 0, 1\}$.
>    - 9 orthogonal contexts of 4 mutually orthogonal rays each.
>    - Exact 2-incidence regularity: each ray belongs to exactly 2 contexts ($9 \times 4 = 36 = 18 \times 2$).
>    - Non-contextual binary valuation obstruction: the context constraint $\sum_{r \in C_k} v(r) = 1$ leads to $2 \sum_i v(r_i) = 9$, which has no solution over integers.
>    - Cohomological characterization as a non-zero Čech 1-cochain obstruction class in $H^1(\mathbb{Z}_2)$.
>
> - `correlations.py`: Pure Python module in exact rational arithmetic (`fractions.Fraction`).
> - `tests/test_correlations.py`: Pytest suite verifying all algebraic bounds, no-signaling constraints, and incidence structures.
> - `lean/ContextualityNonlocality.lean`: Constructive Lean 4 formalization of the LHV bound, rational correlator, and Cabello parity obstruction.
> - `lean/Inventory.lean`: Metatheoretic theorem census and axiom dependency audit.
> - `verify.py`: Verification harness running hygiene checks, pytest, lake build, and axiom verification.
> - `CLAIMS.md`: Precise claim ledger complying with claim hygiene standards.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/verify.py) | Verification and governance harness for Target P208b: Contextuality & Nonlocality. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/verify_sources.py) | Source verification for research/p208b_contextuality_nonlocality. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/CLAIMS.md): Claims and Scope: Target P208b Contextuality & Nonlocality; Claim Assessment Summary; 1. What it supports; 2. What it does not support; 3. Narrowest defensible claim
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/README.md): Target P208b: Rational Bell-CHSH Nonlocality & Cabello 18-Ray Contextuality; Overview; Structure; Verification

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [correlations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/correlations.py) | Exact rational bipartite correlations, Bell-CHSH bounds, and Cabello 18-ray contextuality. Names: DeterministicStrategy, generate_all_deterministic_strategies, verify_deterministic_lhv_bounds, ConvexLHVModel, JointProbabilityTable, make_correlation_table, dot_product_2d, pythagorean_model, pr_box_model, dot_product_4d, verify_cabello_orthogonality, verify_cabello_incidence, build_cabello_incidence_matrix, evaluate_noncontextual_valuation_obstruction, cech_cochain_parity_obstruction |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ContextualityNonlocality.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/lean/ContextualityNonlocality.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/lean/Inventory.lean)

## Test source map

- [tests/test_correlations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/tests/test_correlations.py): 25 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/SOURCE_MANIFEST.json)
- [correlations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/correlations.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/evidence/receipt.json)
- [lean/ContextualityNonlocality.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/lean/ContextualityNonlocality.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/lean/Inventory.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/pyproject.toml)
- [tests/test_correlations.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/tests/test_correlations.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208b_contextuality_nonlocality/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
