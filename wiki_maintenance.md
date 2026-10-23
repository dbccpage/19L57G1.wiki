# Wiki maintenance

## Separate repositories, separate authority

The source is `19L57G1.git`; these pages live in `19L57G1.wiki.git`. Editing the Wiki is not a source-repository merge, an amendment to `CLAUDE.md`, or a revision of a frozen paper. Keep an exact source commit for every documentation edition.

## Structure of this edition

The Home page offers reader/developer/reviewer routes. Curated guides explain core behavior, practical commands, research scopes, freeze precedence, and limitations. Reference pages enumerate all canonical research trees and the public computational definitions. Area indexes link every tracked source file.

The generated references distinguish syntax counts from execution counts, attribute source descriptions, and point to the actual report, manifest, tests, Lean files, and verifier entry points. They are not an evidence-status promotion mechanism.

## Updating safely

1. Resolve the current source head and Wiki head; preserve the existing Wiki history.
2. Read the current source instructions, corrections, and freeze record before revising explanations.
3. Inventory all tracked source files and canonical research-tree registrations again.
4. Inspect changed interfaces and claims, not just changed filenames.
5. Keep source links pinned to the reviewed commit. Do not silently mix snapshots inside one reference edition.
6. Check every internal Wiki target and source path, and execute only documented examples under a recorded environment.
7. Lint Markdown, inspect rendered navigation, and verify the published Wiki commit after pushing.

No new Genesis development gate is needed for this documentation process. A local authoring check is not a new source requirement.

## Handling discrepancies

Name a stale README count as historical; do not invent a fresh passing count. If an older page conflicts with a later freeze, explain precedence and link both. If a proof supports less than a headline, record the narrower scope and source correction rather than strengthening the proof by prose. A source defect discovered during documentation remains a separate proposed repair, not authority to amend sealed or frozen bytes.

## Reproducibility boundary

This edition's [review scope](review_scope_and_findings) is a documentation-level repository review: complete tracked-file coverage, syntax inventory, selected semantic reading, links, and small runnable examples. A future all-gates receipt or independent mathematical review must be separately obtained and described as such.
