# Research reference: evidence_graph

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 56 |
| Python / Lean source files | 26 / 2 |
| Test files / statically named test definitions | 9 / 28 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/evidence_graph/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/README.md):

> AuthorityEffect: None. An index of source statements and independently checked
> evidence. This tree consumes existing sources read-only and does not repair
> their claims, change the seal, or confer authority through an aggregate pass.
>
> The source snapshot and population are frozen before evidence dispositions
> are assigned. Exact inherited prose is represented by a resolving source span,
> its snapshot, Git blob, file digest, and span digest. It is not copied here.
> Import and reference edges do not establish a semantic bridge.
>
> The frozen source is `ed028912e0b06f73dd4c5bfe1bb7c2d0e6f3034f`: 2,665 tracked
> files, 103 indexed research trees, and 23,426 nonblank public text blocks in
> 375 files. The public population is all Markdown under `paper/` and
> `research/`, plus the root README, excluding the scaffold and this consumer.
> The two excluded research directories in the tree index still contribute
> their public prose. The three parked trees retain their declared status.
>
> `evidence/coverage.md` is the readable report. Inventory completion means
> every source block and tree has a disposition. **It does not mean every
> headline is supported.** Only an explicit source/type/binder scope review
> can mark a headline matched. Other statements, including substantive titles,
> have individual unresolved rows; only neutral navigation headings are context.
> The conservative unresolved count includes apparatus and historical text and
> must not be read as a count of false mathematical claims.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/verify.py) | Local pins, tests, typing and an explicitly named Lean report scope. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/CLAIMS.md): Claims
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/README.md): evidence_graph

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [capture.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/capture.py) | Run explicit independent checks in a disposable snapshot checkout. Names: modules_for, Collector, main |
| [corrections.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/corrections.py) | Ingest merged scope corrections while retaining the original evidence. Names: require_merged, ingest, build, main |
| [eg_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_census.py) | Source populations independent of graph links. AuthorityEffect: None. Names: Block, public_paths, text_blocks, headlines, blank_lean_comments, lean_imports, research_rows, import_census |
| [eg_claims.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_claims.py) | Ledger parsing, separate from the complete public-block census. Names: context_heading, LedgerEntry, ledger_entries, source_classification, claim_inventory |
| [eg_curated.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_curated.py) | Explicitly reviewed scope, maps, stages and open obligations. AuthorityEffect: None. Names: apply_reviews, bridges, finite_fixture, stage_frontier_rows |
| [eg_graph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_graph.py) | Ingest source assertions and independently captured evidence. AuthorityEffect: None. Names: source_refs, ingest_capture, link_citations, reviewed_claim, graph_base, validate_complete, theorem_scope_digest |
| [eg_inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_inventory.py) | Estate entry points and explicit unexecuted dispositions. AuthorityEffect: None. Names: declared_options, tree_inventory, require_local_verifier |
| [eg_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_reports.py) | Fresh compiled report framing and payload validation. AuthorityEffect: None. Names: report_program, parse_report, validate_payload |
| [eg_schema.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_schema.py) | Fail-closed record and scope checks. AuthorityEffect: None. Names: required_string, unique_strings, topological_ranks, check_source_values, validate |
| [eg_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_sources.py) | Immutable source access and resolving spans. AuthorityEffect: None. Names: SourceRef, digest, canonical, read_object, git, Blob, tree_blobs, Snapshot, verify_freeze, load_snapshot |
| [eg_views.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_views.py) | Coverage, import populations and owner handoff views. AuthorityEffect: None. Names: enrich_imports, handoff_queue, coverage, dependent_handoff, markdown |
| [graph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/graph.py) | Regenerate and check complete graph artifacts twice. AuthorityEffect: None. Names: build, compare_outputs, main |
| [inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/inventory.py) | Regenerate the source census, without promoting evidence. AuthorityEffect: None. Names: inventory, main |
| [query.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/query.py) | Inspect scoped records without opening the entire generated graph. AuthorityEffect: None. Names: select, main |
| [refresh.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/refresh.py) | Incremental current-head views without rewriting historical evidence. Names: source_paths, referenced_ids, affected_records, refresh_views, refresh, main |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ResearchEvidenceGraph.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/lean/ResearchEvidenceGraph.lean)
- [lean/ResearchEvidenceGraph/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/lean/ResearchEvidenceGraph/AxiomReport.lean)

## Test source map

- [tests/test_artifacts.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_artifacts.py): 1 statically named test definitions.
- [tests/test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_census.py): 6 statically named test definitions.
- [tests/test_claims.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_claims.py): 2 statically named test definitions.
- [tests/test_corrections.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_corrections.py): 6 statically named test definitions.
- [tests/test_examples.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_examples.py): 4 statically named test definitions.
- [tests/test_incremental.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_incremental.py): 2 statically named test definitions.
- [tests/test_inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_inventory.py): 2 statically named test definitions.
- [tests/test_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_reports.py): 2 statically named test definitions.
- [tests/test_schema.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_schema.py): 3 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/README.md)
- [SCHEMA.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/SCHEMA.json)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/SOURCE_MANIFEST.json)
- [TREE_CONTRACT.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/TREE_CONTRACT.json)
- [capture.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/capture.py)
- [compiled_report.lean.in](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/compiled_report.lean.in)
- [correction_reviews.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/correction_reviews.json)
- [corrections.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/corrections.py)
- [eg_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_census.py)
- [eg_claims.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_claims.py)
- [eg_curated.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_curated.py)
- [eg_graph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_graph.py)
- [eg_inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_inventory.py)
- [eg_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_reports.py)
- [eg_schema.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_schema.py)
- [eg_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_sources.py)
- [eg_views.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/eg_views.py)
- [evidence/artifacts.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/artifacts.json)
- [evidence/capture.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/capture.json)
- [evidence/coverage.json.gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/coverage.json.gz)
- [evidence/coverage.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/coverage.md)
- [evidence/graph.json.gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/graph.json.gz)
- [evidence/handoff.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/handoff.json)
- [evidence/imports.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/imports.json)
- [evidence/inventory.json.gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/inventory.json.gz)
- [evidence/ledgers.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/ledgers.json)
- [evidence/section3_handoff.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/section3_handoff.json)
- [evidence/summary.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/evidence/summary.json)
- [graph.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/graph.py)
- [input.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/input.json)
- [inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/inventory.py)
- [lean/ResearchEvidenceGraph.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/lean/ResearchEvidenceGraph.lean)
- [lean/ResearchEvidenceGraph/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/lean/ResearchEvidenceGraph/AxiomReport.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/lean/lean-toolchain)
- [pytest.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/pytest.ini)
- [query.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/query.py)
- [refresh.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/refresh.py)
- [scope_reviews.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/scope_reviews.json)
- [source_population.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/source_population.json)
- [tests/**init**.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/__init__.py)
- [tests/test_artifacts.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_artifacts.py)
- [tests/test_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_census.py)
- [tests/test_claims.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_claims.py)
- [tests/test_corrections.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_corrections.py)
- [tests/test_examples.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_examples.py)
- [tests/test_incremental.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_incremental.py)
- [tests/test_inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_inventory.py)
- [tests/test_reports.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_reports.py)
- [tests/test_schema.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/tests/test_schema.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/verify.py)
- [versions/section3.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/versions/section3.json)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
