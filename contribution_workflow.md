# Contribution workflow

## Establish scope before editing

Read [the current source contract](source_contract), inspect the exact head and dirty state, and identify ownership of each proposed file. Source instructions take precedence over this summary. Do not interpret a Wiki task as permission to change the experiment, contract, freeze, scanner, pin, or evidence classification.

| Proposed change | First question |
| --- | --- |
| Core model, paper, prompt, sealed Lean, or artifacts | Is there explicit author permission to amend a sealed path? |
| Alpha or second-derivation files | Is the file bound by the approved freeze? |
| Research computation | Is it within the tree's declared write root and research authority? |
| New research registration | Does the governing protocol permit the attempt and its generated views? |
| Claim correction | Can the wording be narrowed with exact source/evidence without rewriting historical records? |
| Wiki explanation | Does it remain separate, attributed, source-linked documentation? |

## Isolate local work

Preserve another session's dirty checkout, worktree, branch, and receipts. Work from the current `main` in a suitable isolated checkout. Read historical pins before assuming the latest source is the source a research tree consumed.

Every source PR targets `main` directly. Do not stack it on an unmerged topic branch. The author merges unless explicitly delegating that act.

## Implement the smallest coherent source change

A topic often has a computation, runner, test, proof, and artifact family. Follow the actual generated topic map rather than broad wildcard edits. An authorized source change can require dependent artifact regeneration, but a failed pin is not blanket authority to repin every consumer.

Keep declared inputs distinct from outputs. If a proof supports less than a claim says, narrow the claim and record the correction. Do not retain the broad sentence and point to a hash or passing test as cover.

## Verify and report

Use the existing local verification contract. Record the exact head, selected commands, real passes/failures, skips, and limits. Run the full required local family scope before requesting a source merge; distinguish a focused subset from that full requirement. Do not propose hosted CI or add new gates incidentally.

Stage explicit paths. Review additions, modifications, deletions, artifacts, and before/after scope. Preserve deleted research bytes and ownership before cleanup. Never force-push, reset, or sweep an unrelated dirty tree as routine hygiene.

## Injection discipline

The source contract asks for minimal reversible named defects, observed failure, and recovery. A gate remaining green before and after proves only quietness. Never regenerate a pin or receipt while an injection is live. Record actual injections in the governing record under authorized scope; a documentation review does not authorize manufacturing new source injections.

## Wiki maintenance

GitHub stores Wiki pages in a separate `.wiki.git` repository. Version only documentation, retain earlier page history, validate internal navigation and source targets, and verify remote publication. A Wiki commit is not a source PR, a mathematical result, or publication of a paper. See [Wiki maintenance](wiki_maintenance).
