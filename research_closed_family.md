# Research reference: closed_family

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 18 |
| Python / Lean source files | 3 / 4 |
| Test files / statically named test definitions | 1 / 9 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/closed_family/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/STATUS.md):

> The pinned `Family` of `lean4/Derivation/PresentationNaturality.lean`
> declares, in the span pinned in `SOURCE_MANIFEST.json`, that nothing is
> assumed about closure under composition or inverses and that the family is
> exactly what it lists. `PresIso` already carries `refl`, `symm`, and
> `trans`. This rung builds the closure from those three operations and
> measures what a section owes it.
>
> Native `PROMPT.md` sha256
> `1f57b81d2f56cd340ed2e0d116bf994420f3a40f3e7db5f3a290587f550df0f4`.
> Sources pinned at snapshot `f4b1dcd3d3edc9e4d1557ad71ab8bf199cf762be` of
> `main`: four blobs, one span, and **eight source projections**, each binding
> a contiguous slice of `lean/ClosedFamily/Base.lean` to an exact line range
> of a pinned sealed source, checked at the snapshot and at `HEAD`.
>
> 1. **No prediction freeze.** This rung ran on a direct author instruction in
>    the operator channel, not on a frozen terminalizer charter, so there is
>    no `PREDICTIONS.md` and `verify_pins.py` records zero freezes. Both
>    branches of the substantive question were nonetheless written into
>    `PROMPT.md` before the proof was attempted, and `PROMPT.md` states which
>    one holds nowhere. A reader who wants a pre-registered record has the
>    charter's terminal list and nothing stronger.
> 2. **The operation laws are proved on the transported bundle, not on the
>    records.** `IsNatural` reads exactly one thing about an isomorphism: what
>    its `mapPair` does. Associativity, both units, and both inverse laws are
>    therefore stated and proved there. Equality of `PresIso` records would
>    need function extensionality on two bijections and is not attempted; no
>    sentence in this tree says the records are equal.
> 3. **The closure is a free construction, not an assumption.** `Path` is an
>    inductive type of finite words in the declared arrows and their formal
>    inverses, indexed by its endpoints so that no object equality is ever
>    transported by hand. `pathIso` interprets a word by the pinned `refl`,
>    `symm`, and `trans` and by nothing else.
> 4. **The result is named by what it is.** The structure the closure produces
>    has an outside name; it is not used here, and `test_forbidden.py` carries
>    that name, assembled from fragments, in its scan.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', and every theorem named in 'AxiomReport.lean' reported.  Exit 0 on success, 1 with a named failure otherwise.  AuthorityEffect: None. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/verify_pins.py) | Verify SOURCE_MANIFEST.json: PROVENANCE, which fails: every pinned read-only source is byte-identical at the snapshot; every pinned span (a line range of a pinned file, hashed as its LF-joined lines with trailing LF) matches at the snapshot; each copied Lean projection is an exact declared slice of its pinned source after only the namespace rename; the snaps |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/CLAIM_LEDGER.md): Claim ledger — closed_family
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/PROMPT.md): closed_family — the native run charter; What this rung was asked to do; Write root and seal; Carrier; Refusals in force
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/STATUS.md): closed_family: closing a declared family, and what it costs a section; Frozen inputs; Declared readings; Terminals, each with its scope; What this rung does and does not settle

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ClosedFamily.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily.lean)
- [lean/ClosedFamily/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily/AxiomReport.lean)
- [lean/ClosedFamily/Base.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily/Base.lean)
- [lean/ClosedFamily/Closure.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily/Closure.lean)

## Test source map

- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/test_forbidden.py): 9 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/CLAIM_LEDGER.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/STATUS.md)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/.gitignore)
- [lean/ClosedFamily.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily.lean)
- [lean/ClosedFamily/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily/AxiomReport.lean)
- [lean/ClosedFamily/Base.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily/Base.lean)
- [lean/ClosedFamily/Closure.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/ClosedFamily/Closure.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/pyproject.toml)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/test_forbidden.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/closed_family/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
