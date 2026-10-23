# Research reference: g010_primitive_removal

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 23 |
| Python / Lean source files | 10 / 4 |
| Test files / statically named test definitions | 4 / 18 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/g010_primitive_removal/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/README.md):

> **Terminal Status**: `BOUNDARY_REMOVAL_SEMANTICALLY_EXECUTED`
> **AuthorityEffect**: None.
>
> The G010 module implements operational capability removal within the Genesis execution substrate. Rather than simulating primitive removal through post-hoc output filtering or synthetic classification tables, candidate computational primitives are physically absent from syntax constructors, interpreter dispatch routines, and state representations:
>
> 1. **Branching Removal (`Capability.BRANCHING`)**: The linear straight-line syntax and interpreter contain no conditional jump instructions or branch dispatch cases. State evolution strictly advances the program counter by one step for every non-halting transition.
> 2. **Memory Retention Removal (`Capability.MEMORY_RETENTION`)**: The memoryless machine state contains no persistent memory dictionary or auxiliary store attribute. The instruction set admits no store or load operations.
> 3. **Address Allocation Removal (`Capability.ADDRESS_ALLOCATION`)**: The static address machine possesses no dynamic address allocator or fresh-name generator. All operations are confined to a fixed finite set of static address slots.
>
> Both unrestricted and restricted systems are evaluated across an identical, frozen public observation interface (`PublicView`), ensuring genuine semantic comparison.
>
> ---

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/runner.py) | Comparative execution engine running unrestricted vs restricted systems side-by-side. |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/verify.py) | Verification and governance harness for G010 (Semantic Primitive Removal). |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/verify_sources.py) | Source verification for research/g010_primitive_removal. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/CLAIMS.md): Claims Ledger: G010 Semantic Primitive Removal; Claims Summary Table; Detailed Claim Specifications; CL-G010-01: Capability Definition & Profile Hierarchy; CL-G010-02: Operational Linear Execution Embedding
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/README.md): G010: Semantic Primitive Removal; Overview; Module Architecture; 4-Part Summary (Claim Hygiene Discipline); Verification

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [capability.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/capability.py) | Formal definitions of computational capabilities and capability profiles for G010. Names: Capability, CapabilityProfile, PublicView, Task |
| [obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/obstruction.py) | Constructive obstruction proofs and operational demonstrations for G010. Names: ObstructionWitness, BranchingObstruction, MemoryObstruction, AllocationObstruction, make_conditional_routing_task, make_persistent_retention_task, make_dynamic_allocation_task, make_linear_arithmetic_task, LinearAdapter, verify_adapter_cannot_bypass_branching |
| [restriction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/restriction.py) | Operational capability removal (BOUNDARY_REMOVAL_SEMANTICALLY_EXECUTED). Names: SyntaxRefusal, Instruction, Nop, SetConst, Add, Inc, Emit, Halt, JumpIfZero, JumpIfNotZero, StoreMem, LoadMem, AllocFresh, UnrestrictedState, LinearState, MemorylessState, StaticAddressState, BaseInterpreter, UnrestrictedInterpreter, LinearInterpreter, MemorylessInterpreter, StaticAddressInterpreter, create_interpreter |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Capability.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Capability.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Inventory.lean)
- [lean/Obstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Obstruction.lean)
- [lean/Restriction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Restriction.lean)

## Test source map

- [tests/test_capability.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_capability.py): 4 statically named test definitions.
- [tests/test_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_obstruction.py): 4 statically named test definitions.
- [tests/test_restriction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_restriction.py): 8 statically named test definitions.
- [tests/test_runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_runner.py): 2 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/SOURCE_MANIFEST.json)
- [capability.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/capability.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/evidence/receipt.json)
- [lean/Capability.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Capability.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Inventory.lean)
- [lean/Obstruction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Obstruction.lean)
- [lean/Restriction.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/Restriction.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/lean/lean-toolchain)
- [obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/obstruction.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/pyproject.toml)
- [restriction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/restriction.py)
- [runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/runner.py)
- [tests/test_capability.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_capability.py)
- [tests/test_obstruction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_obstruction.py)
- [tests/test_restriction.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_restriction.py)
- [tests/test_runner.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/tests/test_runner.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g010_primitive_removal/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
