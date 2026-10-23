# Research reference: x300_observer_information

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 14 |
| Python / Lean source files | 4 / 2 |
| Test files / statically named test definitions | 1 / 28 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/x300_observer_information/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/README.md):

> This package implements and verifies observer-relative information models, operational communication channels between distributed observers, the Data Processing Inequality (DPI), exact rational dyadic operational uncertainty, Hartley capacity metrics, memory degradation limits, and Landauer operational erasure accounting.
>
> - `information.py`: Core Python operational information library implementing:
>   - Exact rational discrete probability distributions in $\mathbb{Q}$.
>   - Dyadic distributions with exact rational Shannon uncertainty and divergence in $\mathbb{Q}$.
>   - Hartley capacity metrics over discrete observation alphabets.
>   - Operational communication channels with Markov concatenation and composition.
>   - Data Processing Inequality verification for general and deterministic post-processing.
>   - Distributed observer communication protocols and transmission fidelity calculations.
>   - Memory retention models and lossy coarse-graining projections.
>   - Landauer operational erasure accounting and thermodynamic lower bounds.
> - `tests/test_information.py`: Pytest suite exercising distribution normalization, exact dyadic divergence, Hartley additivity, channel composition associativity, DPI across diverse channel cascades, repetition coding protocols, memory retention monotonicity, and Landauer erasure accounting.
> - `lean/ObserverInformation.lean`: Constructive core Lean 4 formalization containing 17 theorems covering channel composition, DPI for distinguishability and decodability, sufficient statistic preservation, additive Hartley capacity, scaled dyadic uncertainty, sequential memory retention monotonicity, and Landauer operational erasure non-reversibility.
> - `lean/Inventory.lean`: Lean 4 theorem census and axiom dependency audit confirming zero Classical.choice, zero mathlib, and axioms strictly within `{propext, Quot.sound}` (16 axiom-free, 1 depending only on propext).
> - `verify.py`: Top-level verification harness executing source hygiene checks, pytest suite, `lake build`, and Lean axiom audits, emitting `evidence/receipt.json`.
> - `evidence/receipt.json`: Signed verification receipt recording source file sha256 hashes, test counts, and theorem audits.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/verify.py) | Verification and governance harness for Target X300: Observer-Relative Information, Channels & Loss. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/verify_sources.py) | Source verification for research/x300_observer_information. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/CLAIMS.md): Claims Ledger: Target X300 (Observer-Relative Information, Channels & Loss); 1. What it supports; 2. What it does not support; 3. The narrowest defensible claim; 4. The next test needed
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/README.md): Target X300: Observer-Relative Information, Channels & Loss; Package Structure; Execution and Verification; Correction, 2026-09-24: a row that does not sum to 1 is refused; Correction, 2026-09-25: a float probability is refused

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [information.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/information.py) | Target X300: Observer-Relative Information, Channels & Loss. Names: UnnormalizedDistributionError, FloatProbabilityError, DiscreteDistribution, exact_dyadic_divergence, exact_dyadic_cross_entropy, shannon_divergence, product_distribution, marginal_x, marginal_y, mutual_information, exact_dyadic_mutual_information, Channel, DPICertificate, verify_data_processing_inequality, DistributedObserver, OperationalCommunicationProtocol, MemoryRetentionModel, coarse_grain_loss, LandauerReceipt, LandauerAccounting |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/lean/Inventory.lean)
- [lean/ObserverInformation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/lean/ObserverInformation.lean)

## Test source map

- [tests/test_information.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/tests/test_information.py): 28 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/SOURCE_MANIFEST.json)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/evidence/receipt.json)
- [information.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/information.py)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/lean/Inventory.lean)
- [lean/ObserverInformation.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/lean/ObserverInformation.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/pyproject.toml)
- [tests/test_information.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/tests/test_information.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/x300_observer_information/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
