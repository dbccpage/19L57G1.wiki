# Research reference: domain_adapters

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 22 |
| Python / Lean source files | 4 / 4 |
| Test files / statically named test definitions | 1 / 13 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/domain_adapters/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/README.md):

> AuthorityEffect: None.  Plan F of the foundations roadmap.  An adapter
> declares, for an imported domain:
>
> - its carrier, events, step and observation;
> - a commuting translation of its step into the sealed passage step;
> - an observation map with a commuting observation square.
>
> Every law is a field that must be proved.  Nothing is attributed to the
> sealed seed.
>
> - **Adapters compose**, and satisfy the replay square and the
>   observation square for every source path.
> - **Reversible domains collapse.**  If a source step returns to its start
>   in two steps, every translation gives both states the same core.  The
>   passage's core only grows (`native_bridge`), so a reversible domain can
>   be carried by budget and license alone.
> - **Four domains, each with a proof:**

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/run.py) | Write the deterministic receipt of the finite mirror. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/verify.py) | Local pins, tests, typing and an explicitly named Lean report scope. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/CLAIMS.md): Claims
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/README.md): domain_adapters; What it establishes; Checks

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [adapters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/adapters.py) | Exact finite mirror of the domain adapters. Names: bounds, counter_enc, counter_report, h_step, vec_code, matrix_report, tick, mechanics_report, pl_events, license_report, receipt |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ResearchDomainAdapters.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters.lean)
- [lean/ResearchDomainAdapters/Adapter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters/Adapter.lean)
- [lean/ResearchDomainAdapters/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters/AxiomReport.lean)
- [lean/ResearchDomainAdapters/Domains.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters/Domains.lean)

## Test source map

- [tests/test_adapters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/tests/test_adapters.py): 13 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/README.md)
- [SEALED_PINS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/SEALED_PINS.json)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/SOURCE_MANIFEST.json)
- [TREE_CONTRACT.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/TREE_CONTRACT.json)
- [adapters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/adapters.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/evidence/receipt.json)
- [input.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/input.json)
- [lean/ResearchDomainAdapters.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters.lean)
- [lean/ResearchDomainAdapters/Adapter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters/Adapter.lean)
- [lean/ResearchDomainAdapters/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters/AxiomReport.lean)
- [lean/ResearchDomainAdapters/Domains.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/ResearchDomainAdapters/Domains.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/lean/lean-toolchain)
- [mypy.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/mypy.ini)
- [pytest.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/pytest.ini)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/run.py)
- [tests/test_adapters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/tests/test_adapters.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/domain_adapters/verify.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
