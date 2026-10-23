# Research reference: twin_pricing

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 20 |
| Python / Lean source files | 9 / 4 |
| Test files / statically named test definitions | 3 / 16 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/verify_lean.py) | Replay the Lean axiom inventory for research/twin_pricing. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/verify_sources.py) | Verify this tree's source manifest against the repository. |

## Reports, assumptions, claims, and operating notes

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/FINDINGS.md): FINDINGS: Operational Pricing of Dyadic Twin Identification and the Continuum Quotient; VERDICT; THE TWIN OBSTRUCTION; THE PRICE FORMULA; WHAT WOULD HAVE CHANGED OUR MIND

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [python/twin_representation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/twin_representation.py) | Dyadic twin threads, cylinder representations, and quotient canonicalization. Names: DyadicThread, generate_twin_pair, generate_scale_twins, are_elementary_twins, dyadic_valuation, canonical_quotient_key |
| [python/valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/valuation_pricing.py) | Operational valuation pricing algorithms under capability cost mu1 and history cost mu2. Names: twin_count, mu1_scale, mu2_scale, cumulative_mu1, cumulative_mu1_closed_form, cumulative_mu2, cumulative_mu2_closed_form, markov_weighted_scale_cost, cumulative_markov_obstruction, verify_asymptotic_profile |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/Inventory.lean)
- [lean/QuotientTopology.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/QuotientTopology.lean)
- [lean/TwinRelation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/TwinRelation.lean)
- [lean/ValuationPricing.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/ValuationPricing.lean)

## Test source map

- [python/tests/test_twin_representation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/tests/test_twin_representation.py): 6 statically named test definitions.
- [python/tests/test_valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/tests/test_valuation_pricing.py): 8 statically named test definitions.
- [python/tests/test_verify_lean_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/tests/test_verify_lean_reports.py): 2 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [FINDINGS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/FINDINGS.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/SOURCE_MANIFEST.json)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/Inventory.lean)
- [lean/QuotientTopology.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/QuotientTopology.lean)
- [lean/TwinRelation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/TwinRelation.lean)
- [lean/ValuationPricing.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/ValuationPricing.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/lean/lean-toolchain)
- [python/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/__init__.py)
- [python/tests/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/tests/__init__.py)
- [python/tests/test_twin_representation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/tests/test_twin_representation.py)
- [python/tests/test_valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/tests/test_valuation_pricing.py)
- [python/tests/test_verify_lean_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/tests/test_verify_lean_reports.py)
- [python/twin_representation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/twin_representation.py)
- [python/valuation_pricing.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/python/valuation_pricing.py)
- [receipts/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/receipts/lean.json)
- [receipts/lean_axioms.txt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/receipts/lean_axioms.txt)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/twin_pricing/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
