# Research reference: multi_magnitude

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 11 |
| Python / Lean source files | 6 / 0 |
| Test files / statically named test definitions | 1 / 7 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/multi_magnitude/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/README.md):

> This directory resolves and unblocks roadmap leftover **LP4** by:
>
> 1. Constructing a carrier supporting $\ge 2$ operational magnitudes from cyclotomic reduction (carrier V6 in `fresh_characters`).
> 2. Programmatically demonstrating the separation of repair channels across `fresh_characters`, `convention_price`, and `balance_carrier`.
> 3. Emitting byte-pinned verification receipts in `receipts/carrier.json`.
>
> Across previous research trees:
>
> - In `convention_price`, arrow weights were restricted to $\{-1, +1\}$, so every closed walk had magnitude 1. Under magnitude 1, the pairing certificate criterion `certificate_iff_dominated` reduces to $\min(\text{count}(-1), \text{count}(+1)) \le \max(\text{count}(-1), \text{count}(+1))$, which is unconditionally true. Hence, Channel (b) could not refuse any row, and all 10 decided rows evaluated to cell `both` (`CHANNELS_AGREE_ON_DECIDED_ROWS`).
> - In `balance_carrier`, every term in the candidate walk families at $N \in \{6, 7, 12\}$ had magnitude 1 (`DEGENERACY_PERSISTS`).
>
> 1. **Cyclotomic Row-Level Diversity:**
>    - In `cyclotomic.py`, Carrier V6 (reduction modulo the layer's fresh part $\Phi_n(x)$) produces row families carrying $\ge 2$ operational magnitudes.
>    - At part count $n = 3$, the row family has terms $[2, -1, -1]$ (total 0, magnitudes 1 and 2).
>    - At magnitude 1: $\text{count}(-1) = 2, \text{count}(+1) = 0 \implies \text{neg\_dominated is False}$.
>    - At magnitude 2: $\text{count}(+2) = 1, \text{count}(-2) = 0 \implies \text{pos\_dominated is False}$.
>    - Channel (b) refuses a cancellation certificate (`certificate_exists: False`). Across $n \le 60$, 54 row families are diverse, exhibiting 25 distinct magnitudes, with 29 refusals.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_multi_magnitude.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/run_multi_magnitude.py) | Runner for multi-magnitude carrier verification and receipt emission. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/verify_sources.py) | Source verification for research/multi_magnitude. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/CLAIMS.md): multi_magnitude: claims; CL-MULTI-MAGNITUDE
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/README.md): Multi-Magnitude Carrier & Repair Channel Separation; Target 4 Deliverable; Background: The Single-Magnitude Degeneracy Bottleneck; Resolution via Cyclotomic Reduction
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/STATUS.md): multi_magnitude: status

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/carrier.py) | Multi-magnitude generator presentation carrier and repair channel separation. Names: cyclotomic_arrow_variant, closed_walk_weights, channel_row, separation_verdict, compute_channel_a, build_multi_magnitude_census |
| [cyclotomic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/cyclotomic.py) | Cyclotomic reduction carrier (V6) and magnitude census. Names: trim, padd, psub, shift, mono_one, pdivmod, divisors_below, fresh_members, fresh_part, fresh_poly, v6_total, row_family_v6, magnitudes_present, certificate_decision, cyclotomic_census |
| [separation_proof.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/separation_proof.py) | Cross-tree synthesis and formal LP4 unblocking proof. Names: generate_lp4_resolution_report |

## Test source map

- [test_multi_magnitude.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/test_multi_magnitude.py): 7 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/STATUS.md)
- [carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/carrier.py)
- [cyclotomic.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/cyclotomic.py)
- [receipts/carrier.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/receipts/carrier.json)
- [run_multi_magnitude.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/run_multi_magnitude.py)
- [separation_proof.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/separation_proof.py)
- [test_multi_magnitude.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/test_multi_magnitude.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/multi_magnitude/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
