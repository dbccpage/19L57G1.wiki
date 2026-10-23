# Research reference: represented_execution

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 35 |
| Python / Lean source files | 18 / 7 |
| Test files / statically named test definitions | 9 / 111 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/represented_execution/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
> Not registered in `.github/workflows/verify.yml`: its checks run locally
> through `verify.py` (section 6).
>
> **Result.**  A finite setting is encoded as a regime whose operation graphs
> are the instances of binary forms (the merged `setting_translation`).  This
> family executes represented programs by *reading those instances*, in two
> commits.
>
> *Commit 1, the word machine.*  A configuration carries the encoded graph, the
> remaining word of operation indices, the active datum and an output tape;
> one `step` consumes the head `k` of the word by looking the instance
> `(3 + k, [active, y])` up in the graph and moving to `y`; `run` is `iterate
> step` for the length of the word, by definition.  For every finite setting,
> every well-formed word and every admitted datum the run halts with the word
> consumed and the active datum the operations compute (`run_total`,
> `run_encode`) — proved without the machine ever reading the operation
> functions `F.ops`, which enter once, in the statement that reading the graph
> is faithful (`lookup_encode`, through the merged `derivable_op`).  The
> machine is stepwise: a configuration exists after any prefix of the word
> (`iterate_add`), and running `u ++ v` is running `u` and continuing with `v`
> (`run_append`).

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/run.py) | Write and check the artifact Target B consumes: ''evidence/process.json''. |
| [runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/runner.py) | One interpreter, parameterised by what it reads. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/verify_sources.py) | Read-only custody checks for the sealed and merged inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/CLAIMS.md): Claims: represented operations drive a process; Commit 1 — the word machine; CL-RE-01 — reading the encoded graph is faithful; CL-RE-02 — the configuration machine agrees with the graph-reading reference; CL-RE-03 — the word-bridge: the machine computes the operations
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/README.md): Represented execution: represented operations drive a process; 1. Why this is not the merged 'Chains.run' relabeled; 2. The word machine ('lean/Execution.lean'); 3. Control by data ('lean/Control.lean'); 3a. Two loci of activity ('lean/Product.lean')

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/control.py) | Data-dependent control: the represented program drives the process. Names: Controlled, nops, ctrl_form, cstep, events_c, encode_c, program, State, Refusal, Terminal, enabled, enabled_at, fire, successors, step_det, run_det, run, init, trace, with_ops |
| [execution.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/execution.py) | Represented operations drive a process: the configuration machine. Names: ExecutionError, Config, lookup, check_word, step, iterate, run, eval_word, init, resume, replace_edge, remove_edge |
| [product.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/product.py) | Two loci of activity on one carrier, and a run that moves them in turn. Names: pack, fst_of, snd_of, left_op, right_op, swap_op, prod_setting, scheduled, two_locus, locus, destutter, moves_one_locus |
| [rename.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/rename.py) | Renaming the carrier: the machine does not read the names of the data. Names: Renaming, identity, rename_table, rename_pairs, rename_setting, rename_controlled, rename_word, transports, sweep |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Control.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Control.lean)
- [lean/Execution.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Execution.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Inventory.lean)
- [lean/Product.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Product.lean)
- [lean/Rename.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Rename.lean)
- [lean/Runner.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Runner.lean)
- [lean/Schedule.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Schedule.lean)

## Test source map

- [tests/test_control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_control.py): 24 statically named test definitions.
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_evidence.py): 12 statically named test definitions.
- [tests/test_execution.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_execution.py): 16 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_lean_gate.py): 5 statically named test definitions.
- [tests/test_oracle.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_oracle.py): 3 statically named test definitions.
- [tests/test_product.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_product.py): 18 statically named test definitions.
- [tests/test_rename.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_rename.py): 13 statically named test definitions.
- [tests/test_runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_runner.py): 9 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_sources.py): 11 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/SOURCE_MANIFEST.json)
- [control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/control.py)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/evidence/lean.json)
- [evidence/process.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/evidence/process.json)
- [execution.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/execution.py)
- [lean/Control.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Control.lean)
- [lean/Execution.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Execution.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Inventory.lean)
- [lean/Product.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Product.lean)
- [lean/Rename.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Rename.lean)
- [lean/Runner.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Runner.lean)
- [lean/Schedule.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/Schedule.lean)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/lean/lean-toolchain)
- [product.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/product.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/pyproject.toml)
- [rename.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/rename.py)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/run.py)
- [runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/runner.py)
- [tests/test_control.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_control.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_evidence.py)
- [tests/test_execution.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_execution.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_lean_gate.py)
- [tests/test_oracle.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_oracle.py)
- [tests/test_product.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_product.py)
- [tests/test_rename.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_rename.py)
- [tests/test_runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_runner.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/tests/test_sources.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/represented_execution/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
