# Research reference: convention_price

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 26 |
| Python / Lean source files | 10 / 4 |
| Test files / statically named test definitions | 2 / 30 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/convention_price/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/STATUS.md):

> Two named leftovers were consumed, quoted in `PROMPT.md` from their
> own trees: sign_slice `SS-09` (promotion of the occurrence-relabel
> finding requires Lean that tree did not carry), and the sign-repair
> rung's fenced route comparison (slot relabelling against pairing
> certificates, named there as a future rung so it could not be smuggled
> in as done).  This tree carries the Lean, executes the comparison, and
> states both dispositions with their scopes.
>
> Frozen inputs: native `PROMPT.md` sha256
> `6ed89e9be7434fc3d78f03a608c9acf5625670938c749390191efc718f934e6c`;
> predictions frozen at
> `150044ee5a657a12c98516b761784433f56e25a71fc5c380d499e0b585b0ac3a`
> (phases 1-2, before any phase computation) and
> `8c6691c8973ea643b51a87120d38c944b72f6ef1b562f9808576886e6268fbed`
> (phases 3-5, also before any phase computation ran).  Sources read are
> pinned in `SOURCE_MANIFEST.json` at snapshot
> `d54118ca6d8768e6f1ef31cc8e72192f7880f8be`; `verify_pins.py` checks
> them at the snapshot, and reports without failing any that have moved at
> HEAD (see the dated note at the end of this file).  Every prediction was disposed
> CONFIRMED or held; no prediction missed this run (the dispositions are
> in the receipt next to their values).
>
> The operator charter arrived with gaps; per its own rule, each became
> a declared reading here rather than a question:
>
> 1. **Template blocks.**  The charter says "[LAWS] as template v2,
>    verbatim" and the same for [DONE], but no template file exists in
>    this repository.  Reading: the laws and done conditions are
>    reconstructed from chain step 1's own rendering of the same
>    template -- the sign_slice hard-rules and evidence-discipline
>    paragraphs -- and appear so in `PROMPT.md`.
> 2. **A truncated refusal name.**  One refusal identifier between
>    FW-BILL and FW-LEAD arrived cut off in transmission.  Reading:
>    FW-T1, the consumed trees' standing refusal (never cite the pinned
>    packet's pointwise-invariance proof as the answer to a slot
>    question), is adopted by name; `pointwise_parity_blind` re-proves
>    the parity-level fact abstractly instead of citing it.
> 3. **"Three adjacent rank-exchange label actions."**  A three-element
>    rank set has two adjacency-neighbouring exchanges; the charter
>    says three and prices the space as `4^8`.  Reading: the three
>    exchanges of the rank set, each acting on labels by the pinned
>    transport construction; the space is `4^8 = 65536` as priced.
> 4. **One snapshot for two predecessor trees.**  The frozen charter
>    records the original construction reading in which the two consumed
>    trees were combined on this branch.  That history is now superseded:
>    the repaired sign-repair and repinned sign-slice trees were merged
>    first, this tree was rebased onto their shared `main` descendant, and
>    the snapshot above pins that exact merge result.  The nested
>    sign-slice pin verifier is therefore clean at HEAD; no predecessor
>    drift is accepted or hidden.  (2026-09-22: `sign_slice`'s manifest and
>    verifier have both changed on `main` since this was written, so that
>    sentence no longer holds at HEAD.  The change is reported by this
>    tree's own check as drift, not hidden.)  The frozen `PROMPT.md` and
>    `PREDICTIONS.md` remain byte-identical historical inputs.
> 5. **Eleven evidence classes.**  The charter's admissible vocabulary
>    names "the eleven evidence classes" without listing them.  Reading:
>    the eleven listed in `PROMPT.md`, which extend sign_slice's seven
>    with PROVED_THEOREM (this tree carries Lean), CONJECTURE,
>    METATHEORY, and PREDICTION.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_convention_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/run_convention_price.py) | The convention_price run: phases 2-5 computed, receipts written. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', every theorem named in 'AxiomReport.lean' reported, and every theorem the package's modules declare named in 'AxiomReport.lean'.  Exit 0 on success, 1 with a named failure otherwise |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/verify_pins.py) | Verify SOURCE_MANIFEST.json against the snapshot this tree was derived against, and report what has moved since. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/CLAIM_LEDGER.md): Claim ledger -- convention_price
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/PREDICTIONS.md): Predictions, written and hashed before each phase's first computation; Phase 1: ParityLaws (written before the Lean package was compiled); Phase 2: Promotion (written before any phase-2 computation ran); Phase 3: SixLabel (written before the exhaustion ran); Phase 4: ChannelTable (written before the table was computed)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/PROMPT.md): 19L57G1 research run -- the price of the slot convention
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/STATUS.md): convention_price: the price of the slot convention; Declared readings (recorded, not silently chosen); Terminals, each with its scope; Evidence classes and the Lean scoping statement; The injection record

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [channels.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/channels.py) | ChannelTable: the fenced comparison, executed (FINITE_COMPUTATION). Names: signed_variant, weight_list, certificate_by_counting, row, separation_verdict |
| [parity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/parity.py) | Parity bookkeeping (METATHEORY): the Lean parity model echoed in Python for concrete cross-checks.  The Lean package proves the laws on the abstract model; this module computes parities of concrete fibre transports so promotion.py can check Names: perm_parity, relabelled_parity, conjugated, conjugation_obeys_parity_law |
| [promotion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/promotion.py) | Promotion, computational half: the price floor per obstructed two-label census member, decided by full slot-space exhaustion with the pinned predicate as the only verdict source, plus the Lean cure witness ('slot_group_sections') concretize Names: hop_parities, cure_assignment, parity_law_checked, exhaust_slots, exhaust_consumed_classes, cure_verified |
| [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/register.py) | Register: one inspectable row per obstructed census member, with the phase-2 price data (two-label members), the phase-3 outcome (the occupancy-3 square), or the named bound refusal (everything else); the member's channel cell; and the pric Names: build |
| [sixlabel.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/sixlabel.py) | SixLabel: the occupancy-3 square under four-valued slot maps (FINITE_COMPUTATION, FW-LEAD held: nothing here states an outcome; the exhaustion decides). Names: label_action, slot_maps, relabelled_multi, member, binary_crosscheck, pointwise_shaped, exhaust |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/ConventionPrice.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice.lean)
- [lean/ConventionPrice/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice/AxiomReport.lean)
- [lean/ConventionPrice/ParityLaws.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice/ParityLaws.lean)
- [lean/ConventionPrice/Promotion.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice/Promotion.lean)

## Test source map

- [test_convention_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/test_convention_price.py): 24 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/test_forbidden.py): 6 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/.gitattributes)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/STATUS.md)
- [channels.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/channels.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/.gitignore)
- [lean/ConventionPrice.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice.lean)
- [lean/ConventionPrice/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice/AxiomReport.lean)
- [lean/ConventionPrice/ParityLaws.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice/ParityLaws.lean)
- [lean/ConventionPrice/Promotion.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/ConventionPrice/Promotion.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/lean/lean-toolchain)
- [parity.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/parity.py)
- [promotion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/promotion.py)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/pyproject.toml)
- [receipts/convention_price.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/receipts/convention_price.json)
- [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/register.py)
- [run_convention_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/run_convention_price.py)
- [sixlabel.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/sixlabel.py)
- [test_convention_price.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/test_convention_price.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/test_forbidden.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/convention_price/verify_pins.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
