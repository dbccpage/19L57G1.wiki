# Research reference: coherent_process_limits

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 28 |
| Python / Lean source files | 9 / 9 |
| Test files / statically named test definitions | 4 / 54 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/coherent_process_limits/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/README.md):

> AuthorityEffect: None.  Outside the sealed derivation; consumes it read-only.
> Its Lean audit runs in the `lean` job of `.github/workflows/verify.yml`
> (`verify_lean.py --check`); its other checks run locally through `verify.py`
> (section 7).  (2026-09-25: this paragraph used to say the tree was "Not
> registered in `.github/workflows/verify.yml`".  That is withdrawn: the lean
> job has run `verify_lean.py --check` since pull request #253.  No workflow
> step runs its Python tests; its custody verifier runs only inside the
> research job's tree custody census.)
>
> **Result.**  The process of the represented execution family — the merged
> `Control` machine run by its deterministic runner — is observed at finite
> scales, where a scale is the number of steps watched and the observation at
> scale `n` is the tape after `n` steps.  The observations are **compatible at
> every scale** as a theorem: each is a prefix of the next (`obs_prefix`,
> `obs_prefix_add`), because a step only appends.  Abstractly, compatible
> families of finite words over a finite carrier are exactly the sequences
> (`ofSeq_toSeq`, `toSeq_ofSeq`, constructed without choice — a bijection, not
> the limit's universal property, which is not claimed), eventual
> agreement is not compatibility (`eventual_not_compatible`), and the even
> scales have the same threads (`thread_even`, `even_thread`), carried by the
> restriction of a thread to those scales (`restrictEven`, `restrictEven_eq`).  What the tape
> observation loses is the fuel (`lost_fuel`, on the `forever` program); what
> determines the next datum is the program and the active datum
> (`next_active_det`).  A shifted observation is not a function of the prefix
> (`shift_not_local`).  The three verdicts are separate: the observation is
> injective on tapes; the process's image is not dense (no realized tape
> extends `[0, 1, 0, 2]`, since realized tapes are functional — proved for
> every setting and every scale by `obs_functional`, not only computed over a
> class); it is not surjective.  The **connected experiment**: the `forever` program, identified
> from the family's artifact, observed at scales 3, 6, 12 and 24 — one state
> at fuel 24 read by `obs` at four scales, so each observation is a prefix of
> the next by `obs_prefix_add`, the artifact's own recorded tape (six entries)
> a prefix of every finer one and an extension of the coarsest, and the bound `L ≤ 3 · zeros ≤ L + 2` derived at scale 3
> from the visible period holding at every finer scale with the readout
> unchanged.  On the cycle's sequence `i ↦ i % 3` the bound is a theorem for
> every `L` (`zeros_bound`): the frequency of datum 0 is `1 / 3` up to
> `2 / (3 L)`, precision `ε` needs `L ≥ 2 / (3 ε)`.  The run's tape **is** that
> sequence's prefix (`forever_iter`, `forever_obs`), so the bound is a fact
> about the observation itself (`forever_run_bound`) and not only about the
> arithmetic; and the observation does not read the declared fuel while fuel
> lasts (`obs_fuel_indep`).  No interval, circle or
> real number is used; the topology of the thread space is declared — totally
> disconnected — and none of those is claimed.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/run.py) | Write and check this family's record: ''evidence/limits.json''. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/verify.py) | Every check of this family, in order; exit non-zero on the first failure. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/verify_lean.py) | Compile the local proofs and compare their reports to an environment census. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/verify_sources.py) | Read-only custody checks for the sealed and merged inputs this family consumes. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/CLAIMS.md): Claims: coherent finite observations of the represented process; CL-CP-01 — the thread space is the sequence space; CL-CP-02 — eventual agreement is not compatibility; CL-CP-03 — invariance under the even cofinal rescaling; CL-CP-04 — the observations of the process are compatible at every scale
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/README.md): Coherent process limits: the represented process observed at finite scales; 1. The abstract inverse system ('lean/Limits.lean'); 2. The process at step scales ('lean/Observe.lean'); 3. The artifact consumed ('limits.py'); 4. The connected experiment, the verdicts, the failures

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/limits.py) | Coherent finite observations of the represented process, and their limit. Names: LimitsError, bond, compatible, eventually_compatible, of_seq, to_seq, eventual, even_family, shift_obs, next_state, iterate, obs, is_prefix, load_artifact, setting_from_tables, sealed_tables, setting_from_json, recorded_tables, replays, identify_programs, count_zero, bound_holds, identify_loci, two_locus_experiment, connected_experiment, branch_step, frontier, obs_set, fork_family, next_val, orbit_period, periodicity, deterministic_programs, realized_tapes, functional, verdicts, lost_fuel, shift_failure |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Chain.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Chain.lean)
- [lean/Cycle.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Cycle.lean)
- [lean/Fork.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Fork.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Inventory.lean)
- [lean/Limits.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Limits.lean)
- [lean/Observe.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Observe.lean)
- [lean/Periodic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Periodic.lean)
- [lean/Steps.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Steps.lean)
- [lean/TwoLoci.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/TwoLoci.lean)

## Test source map

- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_evidence.py): 15 statically named test definitions.
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_lean_gate.py): 5 statically named test definitions.
- [tests/test_limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_limits.py): 23 statically named test definitions.
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_sources.py): 11 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/SOURCE_MANIFEST.json)
- [evidence/lean.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/evidence/lean.json)
- [evidence/limits.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/evidence/limits.json)
- [lean/Chain.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Chain.lean)
- [lean/Cycle.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Cycle.lean)
- [lean/Fork.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Fork.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Inventory.lean)
- [lean/Limits.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Limits.lean)
- [lean/Observe.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Observe.lean)
- [lean/Periodic.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Periodic.lean)
- [lean/Steps.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/Steps.lean)
- [lean/TwoLoci.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/TwoLoci.lean)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/lean/lean-toolchain)
- [limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/limits.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/pyproject.toml)
- [run.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/run.py)
- [tests/test_evidence.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_evidence.py)
- [tests/test_lean_gate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_lean_gate.py)
- [tests/test_limits.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_limits.py)
- [tests/test_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/tests/test_sources.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/verify.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/verify_lean.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/coherent_process_limits/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
