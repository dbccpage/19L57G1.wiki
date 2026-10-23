# Research reference: instance_demand

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 36 |
| Python / Lean source files | 12 / 6 |
| Test files / statically named test definitions | 7 / 73 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/instance_demand/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/README.md):

> AuthorityEffect: None. OB-1 remains **OPEN** outside two named classes.
> `NoGo.lean` closes the instance channel negatively for `InClass`
> (stored form-0 ternary instructions) and for `I1Class` (stored binary
> form-0 pair instances with distinct endpoints). Native store without
> that tuple's `admitInst` is separately unsatisfiable. This is a staged
> construction attempt with supplied targets and prior exposure, outside the
> sealed derivation.
>
> Stage 4 proves finite termination of repeated emission under the explicitly
> declared host admission procedure. It reaches the least closed extension by
> instance membership on unchanged data and forms. A reachable four-data chain
> needs two nonempty rounds, refuting one-pass idempotence for this emitter.
> The output-admission operation and obligation meaning remain host conventions.
> Channel E1 on `InClass` allows an `admitInst` store; the triple with E2′
> and E3 is unsatisfiable on that class. The I1 pair-instance encoding is
> likewise unsatisfiable for I1E1 ∧ E2′ ∧ E3. E1 and OB-1 remain OPEN
> outside those two classes.
> Neither Outcome A nor full instance-channel impossibility is claimed. Earlier proof and computation payloads remain intact.
> `OBLIGATIONS.md` states the remaining proof targets and distinguishes the literal
> requirement-store condition from the broader instance-channel question.
>
> `lean/EmissionDynamics.lean` defines `rounds r n` by repeatedly applying the
> Stage 3 emitter. Each round computes all paths in the current store, filters
> well-formed and initially unstored outputs, and stores the entire batch before
> the next round. No other events are interleaved. This is a declared host
> iteration law; it is not a production rule added to the native grammar.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/verify.py) | Replay Stages 1 through 4, pin sources, and audit compiled theorem evidence. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/CLAIMS.md): Instance-channel claims: Stages 1 through 4; Notions and assumptions; Clause assessment after Stage 4; Clause assessment after Stage 3; Clause assessment after Stage 2
- [OBLIGATIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/OBLIGATIONS.md): What would close the instance channel of OB-1?; First distinguish the two questions; Target 1: native production of an admission event; Target 2: why the produced payload is an owed separation; Finish with one joined witness, not separate conditional examples
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/README.md): Instance demand: four-stage construction and its open boundary; Stage 4 construction and result; Stage 3 construction and result; Stage 2 construction and result; Stage 1 results retained
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/STATUS.md): instance_demand: status; Scoped no-go for the two-edge instruction class

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/dynamics.py) | Stage 4: finite saturation under the declared admission procedure. Names: slots, budget, Run, run, reference_closure, audit, history, configurations, sweep, chain_sample, report |
| [emitter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/emitter.py) | Stage 3: stored instructions compose stored edges, retaining every path. Names: instructions, edges, raw_outputs, well_formed, pending, emit, functional, lookup_unique, eval_word, reference_outputs, audit, history, all_relations, all_functional_relations, configurations, sweep, sample, report |
| [materialize.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/materialize.py) | Stage 2: finite uniform closure through existing instance admissions. Names: validate, uniform_instances, pending, materialize, read_pairs, audit, sweep, sample, report |
| [probe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/probe.py) | Stage 1 finite controls; event occurrence is not event authorship. Names: instance_events, check_step, configurations, sweep, sample, report |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ClosureMaterialization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/ClosureMaterialization.lean)
- [lean/EmissionDynamics.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/EmissionDynamics.lean)
- [lean/InstanceDemand.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/InstanceDemand.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/Inventory.lean)
- [lean/NoGo.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/NoGo.lean)
- [lean/RepresentedEmitter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/RepresentedEmitter.lean)

## Test source map

- [tests/test_dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_dynamics.py): 13 statically named test definitions.
- [tests/test_emitter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_emitter.py): 13 statically named test definitions.
- [tests/test_i1_nogo.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_i1_nogo.py): 8 statically named test definitions.
- [tests/test_materialize.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_materialize.py): 11 statically named test definitions.
- [tests/test_nogo.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_nogo.py): 13 statically named test definitions.
- [tests/test_probe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_probe.py): 11 statically named test definitions.
- [tests/test_verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_verify.py): 4 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/CLAIMS.md)
- [OBLIGATIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/OBLIGATIONS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/SOURCE_MANIFEST.json)
- [STAGE3_SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/STAGE3_SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/STATUS.md)
- [dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/dynamics.py)
- [emitter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/emitter.py)
- [evidence/computation.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/evidence/computation.json)
- [evidence/dynamics.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/evidence/dynamics.json)
- [evidence/emitter.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/evidence/emitter.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/evidence/lean.json)
- [evidence/materialization.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/evidence/materialization.json)
- [evidence/verification.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/evidence/verification.json)
- [lean/ClosureMaterialization.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/ClosureMaterialization.lean)
- [lean/EmissionDynamics.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/EmissionDynamics.lean)
- [lean/InstanceDemand.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/InstanceDemand.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/Inventory.lean)
- [lean/NoGo.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/NoGo.lean)
- [lean/RepresentedEmitter.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/RepresentedEmitter.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/lean/lean-toolchain)
- [materialize.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/materialize.py)
- [probe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/probe.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/pyproject.toml)
- [tests/test_dynamics.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_dynamics.py)
- [tests/test_emitter.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_emitter.py)
- [tests/test_i1_nogo.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_i1_nogo.py)
- [tests/test_materialize.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_materialize.py)
- [tests/test_nogo.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_nogo.py)
- [tests/test_probe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_probe.py)
- [tests/test_verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/tests/test_verify.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/instance_demand/verify.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
