# Research reference: native_bridge

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | workflow (gate 11) |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 4 / 8 |
| Test files / statically named test definitions | 1 / 23 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/native_bridge/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/README.md):

> AuthorityEffect: None.  This tree reads research traces back as sequences of
> native events, and records a counterexample wherever a reading fails.  It
> imports the sealed Lean package and the sealed Python dynamics read-only,
> and the G013 tree's `Trace` module as a Lake dependency.  It writes nothing
> outside this directory.
>
> A **path** here is indexed by actual steps.  Each constructor's target is
> the state that the sealed step function computes, so no intermediate state
> is free data.  For every deterministic step function:
>
> - paths from `s` to `t` correspond exactly to event lists whose replay from
>   `s` ends at `t`;
> - paths compose, with identities and associativity;
> - the event encoding sends composition to concatenation.
>
> This construction is instantiated three times:
>
> - **The passage dynamics** (`PrimitivePassage.step`).  Native paths and the
>   sealed typed traces correspond both ways, and the sealed erasure theorem
>   is re-derived from the path square.  Refusals persist along paths.
>   Every step keeps every field except budget and license, or strictly
>   grows a size.  So **a cycle can move only the budget and the license**,
>   and both do carry cycles.
> - **The admission kernel** (`Derivation.stepE`).  Its step returns
>   `none` on an ill-formed admission, so paths carry the successful step
>   equations.  Every successful step keeps or
>   grows the regime, so the kernel has no cycle through two distinct
>   regimes.  Token-aware paths map to admission paths whose events are the
>   sealed `eraseHistory`.
> - **G013 traces over passage states.**  A supplied label decoder reads a
>   G013 trace back as a native path exactly when every step is realized by
>   the sealed step.  A one-step G013 trace whose endpoints *are* natively
>   joined is still refused, because its own step is not native.  G013 steps
>   are unconstrained, so a G013 trace is not by itself a native trace.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/run.py) | Write the deterministic receipt of the finite mirror. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/verify.py) | Local pins, tests, typing and an explicitly named Lean report scope. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/CLAIMS.md): Claims
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/README.md): native_bridge; What it establishes; Checks

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/bridge.py) | Exact finite mirror of the native bridge theorems. Names: alphabet, core, size, reachable, dichotomy, components, cycle_report, records, histories, record_report, budget_sim, realize, witness_decoder, realize_report, admission_alphabet, rsize, admission_report, bounds, receipt |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ResearchNativeBridge.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge.lean)
- [lean/ResearchNativeBridge/Admission.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Admission.lean)
- [lean/ResearchNativeBridge/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/AxiomReport.lean)
- [lean/ResearchNativeBridge/Observe.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Observe.lean)
- [lean/ResearchNativeBridge/Passage.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Passage.lean)
- [lean/ResearchNativeBridge/Path.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Path.lean)
- [lean/ResearchNativeBridge/Realize.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Realize.lean)
- [lean/ResearchNativeBridge/Sim.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Sim.lean)

## Test source map

- [tests/test_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/tests/test_bridge.py): 23 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/README.md)
- [SEALED_PINS.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/SEALED_PINS.json)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/SOURCE_MANIFEST.json)
- [TREE_CONTRACT.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/TREE_CONTRACT.json)
- [bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/bridge.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/evidence/receipt.json)
- [input.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/input.json)
- [lean/ResearchNativeBridge.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge.lean)
- [lean/ResearchNativeBridge/Admission.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Admission.lean)
- [lean/ResearchNativeBridge/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/AxiomReport.lean)
- [lean/ResearchNativeBridge/Observe.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Observe.lean)
- [lean/ResearchNativeBridge/Passage.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Passage.lean)
- [lean/ResearchNativeBridge/Path.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Path.lean)
- [lean/ResearchNativeBridge/Realize.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Realize.lean)
- [lean/ResearchNativeBridge/Sim.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/ResearchNativeBridge/Sim.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/lean/lean-toolchain)
- [mypy.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/mypy.ini)
- [pytest.ini](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/pytest.ini)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/run.py)
- [tests/test_bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/tests/test_bridge.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/native_bridge/verify.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
