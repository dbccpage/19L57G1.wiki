# Genesis: a reader's and developer's guide

Genesis (`19L57G1`) studies what follows from an opaque seed under declared finite challenges, what has to be admitted separately, and where the evidence stops. It contains a replayable admission kernel, deterministic searches, Lean proofs, claim ledgers, and a large post-seal research estate.

This Wiki is an explanatory map of the published repository, not an amendment to its sealed experiment, a new derivation, or a certification of all its claims. `AuthorityEffect: None`.

## Start with your question

| I want to... | Start here | Continue with |
| --- | --- | --- |
| Understand the result without running anything | [Overview](genesis_overview) | [Concepts and glossary](concepts_and_glossary), [Reading the papers](papers_and_claim_ledgers) |
| Run a small, concrete example | [Getting started](getting_started) | [Admission kernel](admission_kernel), [Worked examples](worked_examples) |
| Understand finite search and tied answers | [Candidates and costs](candidates_costs_and_ties) | [Isomorphism](isomorphism_and_quotients), [Engine and frontiers](engine_and_frontiers) |
| Review a mathematical claim | [Evidence and provenance](evidence_and_provenance) | [Lean verification](lean_verification), [Limitations](limitations_and_open_obligations) |
| Use the Alpha reference slice | [Alpha harness](alpha_harness) | [Consumer integration](consumer_integration), [Alpha source reference](research_alpha_engine) |
| Find a research package | [Research atlas](research_atlas) | [Every research tree](research_tree_index), [Dependency/build map](build_order_and_dependencies) |
| Contribute without crossing the seal | [Contribution workflow](contribution_workflow) | [Source contract](source_contract), [Research custody](research_verification_and_custody) |
| Understand the frozen second derivation | [Second derivation and freeze](second_derivation_and_freeze) | [Closeout and historical receipts](closeout_and_historical_receipts) |

## The central distinction

```text
Supply / proposal --> observation or evaluation --> retained alternatives
                                                       |
                                             separate authorization
                                                       |
                                             admission + replay
```

A proposal is not an admission. A computed minimum is not authorization. An observer's agreement is not a proof of correspondence. A finite receipt is not an unbounded theorem. These are working boundaries in the implementation, not interchangeable names.

## Explore the repository

- [Repository map](repository_map): every top-level area and complete tracked-file indexes.
- [Python module reference](python_module_reference): public top-level definitions across the computational modules.
- [Research tree index](research_tree_index): every tree in the canonical generated research index, with per-tree source, test, Lean, report, and verifier maps.
- [Local validation](local_validation): the twelve existing gate families; hosted CI is permanently disabled by author decision.
- [Troubleshooting](troubleshooting) and [FAQ](faq): practical answers without weakening evidence boundaries.

## Snapshot and current status

Reviewed source: [`85a83ae7ce64dc2123ff218568a4ecd37e566d33`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), 2026-10-23. The complete inventory contains 3,147 tracked files, 1,240 Python files, and 526 Lean source files. Dedicated references cover all **118 indexed research trees**. All 97 tracked toolchain files pin Lean 4.33.0. These are file inventories, not test or theorem pass counts.

The closeout records three independent axes: research phase **CLOSED_WITH_OPEN_OBSTRUCTIONS**, Alpha reference **READY_WITHIN_DECLARED_SCOPE**, and original seed completion gate **UNSATISFIED**. These are attributed closeout dispositions, not a new whole-repository verification run. [Review scope and findings](review_scope_and_findings) explains the dated evidence, documentation discrepancies, and checks actually performed for this Wiki.
