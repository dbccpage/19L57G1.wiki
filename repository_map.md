# Repository map

The source inventory is complete at commit `85a83ae7ce64dc2123ff218568a4ecd37e566d33`: **3,147 tracked files**. “Complete” here means every tracked path has an inventory entry, not that every theorem, claim, or runtime behavior has been independently reverified.

| Area | Files | Responsibility | Complete index |
| --- | ---: | --- | --- |
| Root | 10 | Contracts, README, licensing, dependency/configuration pins, historical verification | [Root files](files_root) |
| `.claude/` | 11 | Local agent apparatus and skills | [Agent files](files_claude) |
| `.github/` | 1 | Written local verification contract | [Workflow file](files_github) |
| `prompt/` | 2 | Read-only supplied derivational inputs | [Prompt files](files_prompt) |
| `code/` | 61 | Sixty Python files plus tracked support; kernel and runners | [Code files](files_code) |
| `lean4/` | 81 | Sealed proof package and top-level audit apparatus | [Lean files](files_lean4) |
| `tests/` | 63 | Root tests and configuration/support | [Root test files](files_tests) |
| `artifacts/` | 48 | Deterministic exports, full compressed trees, inventories | [Artifact files](files_artifacts) |
| `paper/` | 30 | Main paper, ledgers, corrections, and investigations | [Paper files](files_paper) |
| `ci/` | 22 | Local verification, generation, and custody tooling | [Verifier files](files_ci) |
| `docs/` | 12 | Closeout, Alpha handoff, corrections, generated indexes | [Documentation files](files_docs) |
| `contact/` | 6 | Quarantined analysis and contact manifest | [Contact files](files_contact) |
| `ob1_e2_restatement/` | 3 | Root-level diagnostic packet, not a registered research tree | [Diagnostic files](files_ob1_e2_restatement) |
| `research/` | 2,797 | Individually scoped post-seal research, templates, and shared tooling | [All research files](files_research) |

## How to navigate a topic

The recurring family is computation, runner, tests, Lean proof, and output. Not every topic has all five. The generated [topic index](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/index/topics.md) records actual relationships rather than assuming filenames line up.

For core computation, use [Python module reference](python_module_reference). For post-seal work, the [research index](research_tree_index) links to a dedicated page for every canonically indexed tree. Each page includes its source orientation, verification entry points, implementation symbols, Lean files, tests, reporting documents, and complete file inventory.

## Non-tree research surfaces

`research/_scaffold/` is a template, not an achieved research result. `research/e2e_tests/` is a harness exercising other trees; it is deliberately excluded from the canonical research-tree population. `research/notes/` is prose. Root-level research scripts, including copy/logic inspection tools, are also apparatus rather than independent result trees.

The `contact/analysis/` quarantine is not a channel for importing outside vocabulary into the sealed derivation. Its existence does not establish a bridge between the developments it records.

## Counts that must not be conflated

The inventory has 1,240 Python files and 526 `.lean` files across the entire estate. The sealed `Derivation/` module census has 75 files. Those numbers do not describe the same population. Root test definitions, collected cases, parametrized cases, and historical passing tests are likewise different counts. See [Review scope](review_scope_and_findings).
