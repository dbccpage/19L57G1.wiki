# Research reference: reading_f_iso

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 9 |
| Python / Lean source files | 2 / 1 |
| Test files / statically named test definitions | 0 / 0 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/reading_f_iso/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/STATUS.md):

> - **Gate 11 Status**: Not in Gate 11.
> - **Receipts**: Local receipts only.
> - **Verification**: Verified via Lean lake build and programmatic verification script (`verify.py`).
> - **Relationship to f_class_distinctness**: Restates the same five Challenge-3 F representatives and the same ten `Iso → False` theorems already in `research/f_class_distinctness/lean/FClassDistinctness.lean` (`MarkF`=`U0F`, `DiagF`=`BD_F`, `LinkF`=`BL_F`, `OutF`=`FOUT_F`, `InF`=`FIN_F`). It does not add a new distinctness result.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/verify.py) | Verification script for research/reading_f_iso (Target 2). |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/verify_sources.py) | Source verification for research/reading_f_iso. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/CLAIMS.md): reading_f_iso: claims; CL-READING-F-ISO
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/STATUS.md): reading_f_iso: status

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [ReadingFIso.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/ReadingFIso.lean)

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/CLAIMS.md)
- [ReadingFIso.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/ReadingFIso.lean)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/STATUS.md)
- [lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/lake-manifest.json)
- [lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/lakefile.toml)
- [lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/lean-toolchain)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/reading_f_iso/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
