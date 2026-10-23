# Research reference: p208a_path_interference

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 21 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/p208a_path_interference/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/README.md):

> AuthorityEffect: None.
> Axiom Scope: Exact rational arithmetic in Python; constructive core Lean 4 formalization.
>
> This research directory implements, formalizes, and verifies Target P208a:
>
> 1. Exact rational path valuations across Gaussian rationals $\mathbb{Q}(i)$ and cyclotomic fields $\mathbb{Q}(\zeta_n)$.
> 2. Diamond 2-complex topological networks connecting a source_node to a sink_node via multi-path slit geometries.
> 3. Constructive demonstration of non-zero second-order path_interference $I_2(A, B) \neq 0$ under path_amplitude rotation and shifts.
> 4. Constructive verification that the third-order Sorkin quantity vanishes identically:
>    $$I_3(A, B, C) = P(A \cup B \cup C) - P(A \cup B) - P(A \cup C) - P(B \cup C) + P(A) + P(B) + P(C) \equiv 0$$
> 5. Ruling out higher-order path_interference ($I_k \equiv 0$ for all $k \ge 3$) as a direct algebraic consequence of bilinear path_amplitude valuation.
> 6. Machine-checked formalization in Lean 4 with 30 theorems, zero mathlib, zero Classical.choice, and axioms strictly within `{propext, Quot.sound}`.
>
> - Python reference implementation (`path_interference` engine): Pure Python exact arithmetic reference implementation.
> - `tests/test_interference.py`: 21 pytest test cases verifying arithmetic, parameter sweeps, discrete difference identities, and (since 2026-09-24) the refusals the claims rest on. Correction, 2026-09-24: this line said 15, already stale at 17 before four negative tests were added.
> - `lean/PathInterference.lean`: Formal proofs in Lean 4.
> - `lean/Inventory.lean`: Metatheoretic census auditing all 30 theorems.
> - `verify.py`: End-to-end verification harness.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/verify.py) | Verification and governance harness for Target P208a: path_interference & Vanishing Sorkin I_3. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/verify_sources.py) | Source verification for research/p208a_path_interference. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/CLAIMS.md): Target P208a: Claims and Evidence Ledger; Ledger Overview; Claim 1: Non-Zero Second-Order path_interference ($I_2 \neq 0$); Claim 2: Exact Vanishing of Third-Order Sorkin Quantity ($I_3 \equiv 0$); Claim 3: Ruling Out Higher-Order path_interference ($I_k \equiv 0$ for all $k \ge 3$)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/README.md): Target P208a: path_interference and Vanishing Sorkin I_3 in Diamond 2-Complexes; Overview; Mathematical Architecture; 1. Diamond 2-Complex Topology; 2. Path Valuations and Quadratic Intensity

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [path_interference.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/path_interference.py) | Target P208a: path_interference and Vanishing Sorkin I_3 in Diamond 2-Complexes. Names: GaussianRational, CyclotomicRational, Diamond2Complex, discrete_derivative, higher_order_discrete_difference, verify_constructive_nonzero_i2, run_pythagorean_parameter_sweep, run_cyclotomic_parameter_sweep |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/lean/Inventory.lean)
- [lean/PathInterference.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/lean/PathInterference.lean)

## Test source map

- [tests/test_interference.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/tests/test_interference.py): 21 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/evidence/receipt.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/lean/Inventory.lean)
- [lean/PathInterference.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/lean/PathInterference.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/lean/lean-toolchain)
- [path_interference.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/path_interference.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/pyproject.toml)
- [tests/test_interference.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/tests/test_interference.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/p208a_path_interference/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
