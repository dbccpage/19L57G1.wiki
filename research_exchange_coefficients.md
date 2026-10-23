# Research reference: exchange_coefficients

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 5 / 3 |
| Test files / statically named test definitions | 1 / 11 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/exchange_coefficients/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/README.md):

> This tree ports operator-supplied examples into a separate research package.
> The author requested this comparison after prior discussion and an external
> supplement. It is not an independent or blind derivation. Neither the example
> target nor the added insertion/removal convention follows from the seed.
> No external supplement, manuscript, or local absolute path is a runtime input.
>
> The read-only source is commit
> `cea346d7f3603fd8da374947e76c9b3cd426d122`. `SOURCE_MANIFEST.json` binds its
> twenty-module import closure. Verification stages those exact Git blobs into
> the ignored `lean/pinned/` directory and builds inside this tree. It refuses
> source drift, an unavailable ancestor, and extra or missing staged modules.
>
> Configurations are sorted two-site subsets. Removing or inserting a site
> contributes `(-1)^r`, where `r` is the number of occupied earlier sites;
> inserting at an occupied site gives zero. Each adjacency move receives weight
> minus one. These conventions are explicit additional inputs.
>
> `ExchangeCoefficients.ordered_eq_transport` equates the resulting four-term
> coefficient with the pinned `hopB`/`flipB` coefficient,
> for every loop-free Boolean adjacency and every pair `x < y`, `u < v`.
> `scaled_eq` allows every integer scale; `finite_matrix_eq` gives equality of
> the matrices at every finite site count. Adjacency symmetry is unnecessary
> for this correspondence. The independent Python occupancy implementation uses
> bitsets and does not call transport to build its move matrix.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/verify.py) | Replay the supplied examples and audit their pinned Lean correspondence. |

## Reports, assumptions, claims, and operating notes

- [EXCHANGE_SIGN_INDEX.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/EXCHANGE_SIGN_INDEX.md): A finite sign index at the exchange boundary; Where the extra structure enters; Exact finite result; Relational/index interpretation
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/README.md): Ordered coefficients and exchange transport; Declared convention and proved correspondence; Reproducible examples; Run locally; Integration limit

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [bipartite_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/bipartite_index.py) | Finite index of two-occupant, unit-move presentation certificates. Names: GraphKey, DiagonalSigns, OddLoop, Record, graph_key, bipartition, linear_forest, classify_matrix, verify_certificate, analyze, all_records, inverted_index, query, catalog |
| [claim_example.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/claim_example.py) | Worked example of a finite claim schema, not a natural-language truth gate. Names: is_matrix, assess, examples |
| [examples.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/examples.py) | Exact ordered-occupancy and exchange-transport examples. Names: adjacency, transport, exchange_matrix, remove, insert, occupancy_matrix, compose_on_basis, add_vectors, verify_operator_identities, multiply, charpoly, determinant, poly_value, verify_charpoly, gauge_solutions, loop_sign, report, main |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ClaimExample.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/ClaimExample.lean)
- [lean/ExamplesAudit.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/ExamplesAudit.lean)
- [lean/ExchangeCoefficients.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/ExchangeCoefficients.lean)

## Test source map

- [test_examples.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/test_examples.py): 11 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/.gitignore)
- [AXIOM_DECLARATIONS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/AXIOM_DECLARATIONS.json)
- [EXCHANGE_SIGN_INDEX.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/EXCHANGE_SIGN_INDEX.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/SOURCE_MANIFEST.json)
- [bipartite_index.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/bipartite_index.py)
- [claim_example.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/claim_example.py)
- [evidence/bipartite_catalog.jsonl](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/evidence/bipartite_catalog.jsonl)
- [evidence/bipartite_summary.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/evidence/bipartite_summary.json)
- [evidence/claims.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/evidence/claims.json)
- [evidence/examples.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/evidence/examples.json)
- [evidence/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/evidence/lean_axioms.txt)
- [evidence/lean_build.log](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/evidence/lean_build.log)
- [evidence/verification.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/evidence/verification.json)
- [examples.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/examples.py)
- [lean/ClaimExample.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/ClaimExample.lean)
- [lean/ExamplesAudit.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/ExamplesAudit.lean)
- [lean/ExchangeCoefficients.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/ExchangeCoefficients.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/lean/lean-toolchain)
- [test_examples.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/test_examples.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/exchange_coefficients/verify.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
