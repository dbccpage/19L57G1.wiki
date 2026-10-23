# Research reference: diagonal_identity

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 8 / 7 |
| Test files / statically named test definitions | 2 / 40 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/diagonal_identity/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/README.md):

> AuthorityEffect: None. Outside the sealed derivation; consumes it read-only.
>
> Are `PrimDiff.obstruction_under_irrefl` and the covering theorems restated
> from `research/unboundedness/lean/Continuum.lean` one obstruction, or two?
>
> **Dual shapes on declared carriers. Identity not proved.** Terminal:
> `DUAL_NOT_IDENTITY_ON_DECLARED_CARRIERS`.
>
> - Pair-id: `d2Const : Bool → Unit` is not injective; `Push D2 d2Const`
>   violates `Irrefl`. This map is not a covering family (`Bool ≠ Nat`).
> - Family-miss: no `S : Nat → (Nat → Fin c)` (`c ≥ 2`) is surjective. The
>   missed row is `diagFlip` at `flipFin`. `S` is not the D2 constant map.
>
> They are not instances of each other on those carriers. `diagFlip` packages
> the covering side only. Identity of `obstruction_under_irrefl` with
> `seq_uncountable` is not proved.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/check_coverage.py) | CANONICAL research-tree coverage gate — copy this into a new tree. |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/run.py) | CANONICAL research-tree record runner — copy this into a new tree. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/verify_lean.py) | Build this tree's Lean package and audit the axiom reports it prints. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/verify_pins.py) | Verify this tree's source manifest against the repository. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/verify_sources.py) | Custody wrapper for the scaffold runner. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/CLAIM_LEDGER.md): Claim ledger — covering-miss versus identifying-push
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/README.md): Diagonal identity — covering-miss versus identifying-push; Question; Standing; Layout; Commands
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/STATUS.md): STATUS — diagonal identity; Terminal; What is proved here; What is not proved; Import style

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [diagonal_identity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/diagonal_identity.py) | Deterministic record of the typed-split standing. Names: formula_bodies, formulas_match, record, standing |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/DiagonalIdentity.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity.lean)
- [lean/DiagonalIdentity/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/AxiomReport.lean)
- [lean/DiagonalIdentity/Collapse.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Collapse.lean)
- [lean/DiagonalIdentity/Combinator.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Combinator.lean)
- [lean/DiagonalIdentity/Covering.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Covering.lean)
- [lean/DiagonalIdentity/Dual.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Dual.lean)
- [lean/DiagonalIdentity/Split.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Split.lean)

## Test source map

- [tests/test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/tests/test_forbidden.py): 4 statically named test definitions.
- [tests/test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/tests/test_pins.py): 36 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.coveragerc](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/.coveragerc)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/CLAIM_LEDGER.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/STATUS.md)
- [check_coverage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/check_coverage.py)
- [diagonal_identity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/diagonal_identity.py)
- [evidence/diagonal_identity.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/evidence/diagonal_identity.json)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/.gitignore)
- [lean/DiagonalIdentity.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity.lean)
- [lean/DiagonalIdentity/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/AxiomReport.lean)
- [lean/DiagonalIdentity/Collapse.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Collapse.lean)
- [lean/DiagonalIdentity/Combinator.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Combinator.lean)
- [lean/DiagonalIdentity/Covering.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Covering.lean)
- [lean/DiagonalIdentity/Dual.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Dual.lean)
- [lean/DiagonalIdentity/Split.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/DiagonalIdentity/Split.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/run.py)
- [tests/test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/tests/test_forbidden.py)
- [tests/test_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/tests/test_pins.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/verify_pins.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/diagonal_identity/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
