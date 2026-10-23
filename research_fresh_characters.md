# Research reference: fresh_characters

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | no exact tree path found |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 31 |
| Python / Lean source files | 10 / 7 |
| Test files / statically named test definitions | 2 / 32 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/fresh_characters/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/STATUS.md):

> Chain step 4, after sign_slice, convention_price, and balance_carrier. This
> run executes the rung balance_carrier named and did not start: the signed
> total, over the fresh members of a layer, of one of that layer's characters.
>
> The growth of the running balance is a protected open of this run. No
> sentence here is about how it behaves past the last computed checkpoint, in
> either direction.
>
> Native `PROMPT.md` sha256
> `d45ba3e4827806458f19d3ec7d7ce8b4b474aab51a1a11d50d5a8b8b03d78348`.
> Predictions frozen at
> `aeb3d7728e98c98e1d2a00cd22145d5f198d8af9b0df28b63b301bb03534699f`
> (freeze 1, stages 1 to 3) and
> `aa37d38170d20a3978331bab7e297a199c1e9c1c1d648ff2ef4c4a61d83a2abe`
> (freeze 2, stages 4 and 5). Sources are pinned in `SOURCE_MANIFEST.json` at
> snapshot `f4b1dcd3d3edc9e4d1557ad71ab8bf199cf762be` of `main`;
> `verify_pins.py` checks eleven blobs, three spans, and three exact source
> projections at the snapshot and at `HEAD`.
>
> 1. **FW-LEAD is BREACHED for this run, and the breach is this session's.**
>    The charter says the author's expectation is sealed and the run never sees
>    it. The plaintext of that sealed file was **written by this same session,
>    earlier the same day, when the operator packet was drafted**. So the
>    blindness the outside-bet mechanism assumes did not hold here. What
>    remains true and checkable: the commitment hash in
>    `SOURCE_MANIFEST.json` matches the file the author holds, the file was not
>    reopened during the run, and every branch of stages 2 and 4 was written
>    into `PREDICTIONS.md` as a pre-agreed terminal. What is no longer true is
>    that the run was blind to the expectation. **The author should score this
>    run's bet as void, or score it knowing this.** Recorded here rather than
>    left for a reader to infer from the session history.
> 2. **The freeze order was violated for the Lean half of stages 1 to 3.** The
>    Lean package was written and built before `PREDICTIONS.md` existed. Freeze
>    1 therefore records those decided values under "already obtained" and
>    predicts only the Python side, which had not run. Freeze 2 is prospective
>    without exception: it was hashed before `magnitude_census.py` existed and
>    before any census value was computed. The defect is in the order, not in
>    the values.
> 3. **A sixth menu member was added at freeze time.** The operator's menu named
>    five carriers and said "at least these five". V4 quotients by the total of
>    ALL members; this tree's own vocabulary distinguishes all members from
>    FRESH members, so the sibling quotient — by the layer's fresh part,
>    defined by the same divisor recursion the pinned balance uses — is the
>    obvious sixth, and omitting it would have been a gap in the menu rather
>    than a discipline. It is V6, and it is the member that met stage 2.
> 4. **Two family kinds are censused in stage 4, and the reason is structural.**
>    The certificate criterion reads a list of integers. Under V6 the terms of
>    one total are members of the value carrier, not integers, so the term list
>    of a single total is not a list the criterion can read. The declared
>    substitute, fixed in freeze 2 before any census ran, is the ROW family:
>    the totals at every step of one layer. Both kinds are censused and every
>    terminal says which kind it belongs to.
> 5. **The direct cross-check bound is 600, not the 10000 the operator asked
>    for.** Reducing a total costs roughly the cube of the part count in this
>    implementation: `400` takes about eight seconds and `1000` is out of
>    reach. The totals are therefore recomputed directly to `600`; the pinned
>    running-balance checkpoints to `1000000` are recomputed from the BALANCE
>    recursion alone, which is the pinned object, and no sentence says the
>    totals were recomputed there.
> 6. **Source policy: verbatim reconstruction.** `Receiver.lean` and
>    `Balance.lean` are byte-identical to balance_carrier's reconstructions
>    apart from the outer namespace, the snapshot id in the pin note, and the
>    tree's name; both are verbatim from the same pinned blobs, and
>    `verify_pins.py` checks the projection against the pinned source rather
>    than against the sibling. `Steps.lean` is new here and reconstructs the
>    pinned step action.
> 7. **The fresh-part module is named for the fresh part.** An earlier draft
>    named it after the outside object it computes; that name was a fragment of
>    an outside word and was replaced before anything was committed. The module
>    is `FreshPart.lean` and the name describes what the divisor recursion
>    produces.
> 8. **Two balance routes.** The pinned recursion is implemented literally in
>    `balance_table_reference` and forward-accumulated in `balance_table`; the
>    two are cross-checked to part count `300` by test, and only the fast route
>    can reach `1000000`.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_fresh_characters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/run_fresh_characters.py) | Run every stage and write the receipts deterministically (''--out DIR''). |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', and every theorem named in 'AxiomReport.lean' reported.  A manual receipt: no CI gate runs this file.  Exit 0 on success, 1 with a named failure otherwise. AuthorityEffect: None. |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/verify_pins.py) | Verify SOURCE_MANIFEST.json against the snapshot this tree was derived against, and report what has moved since. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/CLAIM_LEDGER.md): Claim ledger — fresh_characters
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/PREDICTIONS.md): Predictions, frozen per freeze; Chronology, stated exactly; The value-carrier menu, frozen (stage 1); The step rules, frozen (stage 2); Freeze 1 — stages 1 to 3
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/PROMPT.md): fresh_characters — the native run charter; Write root and seal; Carrier; The three consumed leftovers, quoted by pin; Native translation
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/STATUS.md): fresh_characters: the layer's characters and their fresh totals; Frozen inputs; Declared readings, recorded and not silently chosen; Terminals, each with its scope; The two conjectures, stated as conjectures

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [characters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/characters.py) | Stage 1: the layer's characters, the value-carrier menu, and the fresh totals, recomputed independently of Lean. Names: fresh_members, fresh_count, exponent, fresh_exp, divisors_below, divisors, balance_table_reference, balance_table, step_of, trim, padd, psub, shift, mono_one, pdivmod, layer_diff, fresh_part, fresh_poly, TotalReport, total, target_report |
| [divisor_recursion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/divisor_recursion.py) | Stage 3: what the divisor relation does to the totals. Names: integer_total, divisor_total, report |
| [fresh_totals.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/fresh_totals.py) | Stage 2: the exhaustive search for a menu member and a step rule whose fresh total is the balance. Names: pair_label, evaluate_pair, running_balance, search, cross_check, report |
| [magnitude_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/magnitude_census.py) | Stage 4: the magnitude census, and the cancellation-certificate criterion put to work on it. Names: magnitudes_present, dominated_nonneg, dominated_nonpos, certificate_decision, has_certificate_by_search, term_family, row_family, census_row, report |
| [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/register.py) | Stage 5: the register and the leftovers. Names: report |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/FreshCharacters.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters.lean)
- [lean/FreshCharacters/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/AxiomReport.lean)
- [lean/FreshCharacters/Balance.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Balance.lean)
- [lean/FreshCharacters/Characters.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Characters.lean)
- [lean/FreshCharacters/FreshPart.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/FreshPart.lean)
- [lean/FreshCharacters/Receiver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Receiver.lean)
- [lean/FreshCharacters/Steps.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Steps.lean)

## Test source map

- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/test_forbidden.py): 9 statically named test definitions.
- [test_fresh_characters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/test_fresh_characters.py): 23 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/STATUS.md)
- [characters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/characters.py)
- [divisor_recursion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/divisor_recursion.py)
- [fresh_totals.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/fresh_totals.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/.gitignore)
- [lean/FreshCharacters.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters.lean)
- [lean/FreshCharacters/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/AxiomReport.lean)
- [lean/FreshCharacters/Balance.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Balance.lean)
- [lean/FreshCharacters/Characters.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Characters.lean)
- [lean/FreshCharacters/FreshPart.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/FreshPart.lean)
- [lean/FreshCharacters/Receiver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Receiver.lean)
- [lean/FreshCharacters/Steps.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/FreshCharacters/Steps.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/lean/lean-toolchain)
- [magnitude_census.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/magnitude_census.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/pyproject.toml)
- [receipts/fresh_characters.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/receipts/fresh_characters.json)
- [receipts/tau.yaml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/receipts/tau.yaml)
- [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/register.py)
- [run_fresh_characters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/run_fresh_characters.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/test_forbidden.py)
- [test_fresh_characters.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/test_fresh_characters.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/fresh_characters/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
