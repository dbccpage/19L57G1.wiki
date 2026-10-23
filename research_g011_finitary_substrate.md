# Research reference: g011_finitary_substrate

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 12 / 5 |
| Test files / statically named test definitions | 5 / 30 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/g011_finitary_substrate/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/README.md):

> This research package implements and formalizes **G011 (Internal Finitary Substrate)** within the Genesis research program. The objective is to derive object-level identity, finite ordinals, hierarchical tree addresses, deterministic address freshness allocation, and fuel-bounded structural recursion internally, without reliance on host `Nat`, host memory addresses, or ambient host loop counters.
>
> ---
>
> ---
>
> Adhering strictly to the Claim Hygiene Rule:
>
> 1. **What it supports:**
>    - Demonstrates that finite ordinals, arithmetic, tree addresses, disjoint address allocation, and fuel-bounded recursion can be derived and executed constructively without host integers or host pointers.
>    - Shows in this formal setting that all 176 compiled Lean declarations depend strictly on permitted constructive axioms within `{"propext", "Quot.sound"}` with zero reliance on `Classical.choice` or `mathlib`.
>    - Confirms that deterministic freshness allocation produces an address disjoint from all elements in any finite allocated registry.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/verify.py) | Master Verification Script for G011 Finitary Substrate. |
| [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/verify_sources.py) | Source verification for research/g011_finitary_substrate. |

## Reports, assumptions, claims, and operating notes

- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/CLAIMS.md): Claims Ledger: G011 Internal Finitary Substrate; Claims Summary Table; Detailed Claim Specifications; CL-G011-01: Endogenous Ordinal Identity & Ordering; CL-G011-02: Inductive Arithmetic & Decidable Trichotomy
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/README.md): G011: Internal Finitary Substrate; Overview; Package Architecture; 1. Python Implementation & Test Suite; 2. Lean 4 Constructive Package

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [address.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/address.py) | Hierarchical Tree Addresses. Names: Address, Root, Child |
| [freshness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/freshness.py) | Deterministic Address Freshness Allocator. Names: root_branch_index, max_branch_index, has_branch, fresh_index, fresh_address, AddressRegistry |
| [ordinals.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/ordinals.py) | Pure Inductive Finitary Ordinals. Names: Ordinal, Zero, Succ |
| [recursion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/recursion.py) | Fuel-Bounded Endogenous Structural Recursion. Names: Val, NumVal, AddrVal, Instr, Nop, SetZero, SuccReg, PredReg, CopyReg, AllocAddr, WriteMem, ReadMem, Jump, BranchIfZero, Halt, State, fetch, step, ExecResult, Halted, OutOfFuel, run_with_fuel, rec_fuel |
| [substrate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/substrate.py) | G011: Endogenous Operational Finitary Substrate. Names: build_finitary_substrate |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/Address.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Address.lean)
- [lean/Freshness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Freshness.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Inventory.lean)
- [lean/Ordinal.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Ordinal.lean)
- [lean/Recursion.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Recursion.lean)

## Test source map

- [tests/test_address.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_address.py): 6 statically named test definitions.
- [tests/test_freshness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_freshness.py): 7 statically named test definitions.
- [tests/test_ordinals.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_ordinals.py): 7 statically named test definitions.
- [tests/test_recursion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_recursion.py): 7 statically named test definitions.
- [tests/test_substrate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_substrate.py): 3 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/.gitignore)
- [CLAIMS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/CLAIMS.md)
- [README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/README.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/SOURCE_MANIFEST.json)
- [address.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/address.py)
- [evidence/receipt.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/evidence/receipt.json)
- [freshness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/freshness.py)
- [lean/Address.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Address.lean)
- [lean/Freshness.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Freshness.lean)
- [lean/Inventory.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Inventory.lean)
- [lean/Ordinal.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Ordinal.lean)
- [lean/Recursion.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/Recursion.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/lake-manifest.json)
- [lean/lakefile.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/lakefile.toml)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/lean/lean-toolchain)
- [ordinals.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/ordinals.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/pyproject.toml)
- [recursion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/recursion.py)
- [substrate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/substrate.py)
- [tests/test_address.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_address.py)
- [tests/test_freshness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_freshness.py)
- [tests/test_ordinals.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_ordinals.py)
- [tests/test_recursion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_recursion.py)
- [tests/test_substrate.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/tests/test_substrate.py)
- [verify.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/verify.py)
- [verify_sources.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/g011_finitary_substrate/verify_sources.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
