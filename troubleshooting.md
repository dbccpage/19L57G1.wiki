# Troubleshooting

## Imports work in pytest but not a script

Root pytest configuration adds `code/` to the import path. Set `$env:PYTHONPATH = "code"` when running ordinary scripts from the repository root. A research tree may have a different package/import arrangement; use its instructions rather than adding every directory globally.

## A verifier cannot find an old Git object

Check whether the clone is shallow. Historical source manifests and some staged Lean audits require the exact old blob, not merely the current file. Use an appropriate full-history checkout. Do not repin to HEAD, vendor a convenient replacement, or reinterpret the absent source as a verified match.

## Bare Lake cannot find `sealed` or `pinned` imports

Some trees deliberately keep staged snapshot sources ignored. Their verifier materializes exact blobs before building. Consult the generated build recipe and tree entry point. Copying current sources into the ignored directory can destroy the intended historical comparison.

## The Lean log contains no axiom reports

A cached build can do no work. The axiom receipt requires the actual expected `#print axioms` output, not only exit zero. Rebuild the audit roots as directed by the existing contract, then run both report comparison and the declaration census at their correct scopes.

## “Why is `Classical.choice` rejected here?”

Genesis's named `Derivation` axiom boundary is `{propext, Quot.sound}`. It is a deliberate local restriction, not a global ban applying to every companion repository. The top-level parked-audit apparatus and each research package have separately stated populations. See [Lean verification](lean_verification).

## Coverage is missing or stale

Use the same interpreter for coverage and tests: `python -m coverage`, not a shell executable from another environment. Check the report's configured population and source modification times. A stale report is not cured by rerunning only the threshold checker. Root Python configuration requests 3.14; a demonstration on 3.12 does not satisfy that job.

## A source changed but its historical verifier reports only DRIFT

That can be the current snapshot-custody policy working as intended. Read `docs/research_pin_scope.md` and the actual tree verifier. Historical identity and present-currentness are different questions. Conversely, a tree's own strict input can still fail: do not assume all drift is permitted.

## A tree is “local receipt only” but the Lean job names it

The generated registration column reads only the research job. Inspect both jobs and the exact command. Neither a path mention nor registration establishes a successful execution.

## The frozen paper says “not frozen”

Read closeout section 9.4. The author approved the final manifest on September 28 and intentionally left the bound headers unchanged. Do not edit the header to “repair” the historical record.

## A check is red or a build is expensive

Capture the exact command, head, population, and error. Inspect the expected-failure pin without adopting a new failure. Avoid parallel full-estate builds; local package dependencies can share caches and exhaust memory. Never clear a broad user directory or edit a pin simply to make a rollup green.

## There are no hosted checks

That is expected policy. Run the existing required local scope and retain its receipt. Do not propose enabling or restoring Actions.

Sources and entry points are linked in [Local validation](local_validation), [Research custody](research_verification_and_custody), and [Build order](build_order_and_dependencies).
