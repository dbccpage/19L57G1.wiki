# Research reference: balance_carrier

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

[Research directory](https://github.com/dbccpage/19L57G1/tree/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/) | [Research atlas](research_atlas) | [All research trees](research_tree_index)

## Scope and reading precautions

This tree is outside the sealed derivation. Its terminology and local results do not amend the seed or establish a bridge to another carrier. The excerpt below is attributed source prose, not an independent endorsement. Read dated corrections, the claim ledger, and the manifest together.

| Snapshot fact | Value |
| --- | --- |
| Research-job registration | local receipt only |
| Named in Lean-job commands or working directories | yes; inspect the exact step |
| Recorded maintenance status | blank; no activity claim |
| Tracked files | 30 |
| Python / Lean source files | 10 / 6 |
| Test files / statically named test definitions | 2 / 32 |

Static test definitions are not collected test cases, execution results, coverage, or a pass count. Registration in the research job does not imply registration of every local check. A Lean-job path mention is a textual inventory, not a passing receipt.

## Source-provided orientation

From [research/balance_carrier/STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/STATUS.md):

> Three named leftovers were consumed, pinned in `PROMPT.md` from their own
> trees: the natural_sections layer-balance registration (the growth OPEN
> and the named NEXT question, quoted by pin because its span carries a
> word the census watches), the convention_price CHANNELS terminal (LP4,
> magnitude diversity), and the layer-balance receipt with its
> kernel-decided checkpoints.  This tree builds the observer that grades
> the layers and proves it in core Lean; declares a finite class of signed
> counts on the divisor family and searches it exhaustively for the running
> balance; prices LP4 on the carriers' own signed families; recomputes the
> running balance three ways at the pinned checkpoints; and registers the
> leftovers, the next rung among them, executed nowhere.
>
> The growth question is a protected open of this run.  No sentence here is
> about how the running balance behaves past the last computed checkpoint.
>
> Native `PROMPT.md` sha256
> `ef50dbe708942458876d21a3219b1afa740da6de68edff9cc77021b81f1813fb`;
> predictions frozen at
> `83e7ab7cfd3c929613b580c230c39a199383d77050a478dfdd91deace37b3828`
> (stages 1-2, before any stage computation and before the first compile)
> and
> `626936375324eead6d3444959d442e32eca2f86d27e6742de57db4926f0d5f6e`
> (stages 3-5, after stage 2 closed and before any stage-3 computation).
> `verify_pins.py` reconstructs and hashes both content states from the final
> append-only file.  It does not provide an external timestamp, so the stated
> before/after chronology remains an operator report rather than a receipt.
> Sources are pinned in `SOURCE_MANIFEST.json` at snapshot
> `be7476868e496e06d5dec6599fa4346394c512bd` of `main`; `verify_pins.py`
> checks the eight blobs and the two spans at the snapshot, and reports any
> that have moved at HEAD without failing (see the dated note at the end of
> this file).
> The parallel track (`research/role_census/`) was live on its own branch
> when this run started; this tree pins `main`, never that branch, and read
> nothing from it.  One prediction missed (P3.5); it is recorded below next
> to its value and was not edited.

## Local verification and generation entry points

Inspect the linked tree instructions and each program's argument parser before running it. Options differ across trees. Some verifiers need full Git history or stage pinned sources; generation and injection scripts can write files. No program in this table was executed merely by inventorying it.

| Program | Source description |
| --- | --- |
| [run_balance_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/run_balance_carrier.py) | Run every stage and write the receipts deterministically (''--out DIR''): ''receipts/balance_carrier.json'' and ''receipts/tau.yaml''. |
| [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/verify_lean.py) | Build the self-contained Lean package and audit it: no forbidden token in any committed '.lean' source, every '#print axioms' report within the whitelist '{propext, Quot.sound}', every theorem named in 'AxiomReport.lean' reported, and every theorem the package's modules declare named in 'AxiomReport.lean'.  Exit 0 on success, 1 with a named failure otherwise |
| [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/verify_pins.py) | Verify SOURCE_MANIFEST.json against the snapshot this tree was derived against, and report what has moved since. |

## Reports, assumptions, claims, and operating notes

- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/CLAIM_LEDGER.md): Claim ledger -- balance_carrier
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/PREDICTIONS.md): Predictions, written and hashed before each stage's first computation; Stage 1: LayerObserver (written before the Lean package was compiled); Stage 2: WalkCarrier (written before any stage-2 computation ran); The weight menu (frozen); The count menu (frozen)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/PROMPT.md): 19L57G1 research run -- the balance carrier; Charter; The carrier; Supply; Vocabulary
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/STATUS.md): balance_carrier: the balance carrier; Frozen inputs; Declared readings (recorded, not silently chosen); Terminals, each with its scope; The conjecture (CONJECTURE, proved nowhere)

## Python implementation map

Public names below are syntax-level definitions, not an API stability promise or proof inventory.

| Module | Description and public top-level names |
| --- | --- |
| [growth_checkpoints.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/growth_checkpoints.py) | Stage 4: growth checkpoints -- a protected open. Names: reduced, ratio_decimal, running_maximum, report |
| [layer_observer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/layer_observer.py) | Stage 1, the computational side: the layer observer recomputed. Names: raw_observer, is_fresh, same_element, fresh_representations, observer_misses, fresh_values_per_layer, grade_misses, divides_misses, report |
| [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/register.py) | Stage 5: the register and the leftovers. Names: register |
| [signed_table.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/signed_table.py) | Stage 3: the signed family table -- LP4 on the carrier's own families. Names: magnitudes_present, dominated_nonneg, dominated_nonpos, certificate_decision, s1b_terms, s2_terms, family_row, report |
| [walk_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/walk_carrier.py) | Stage 2: the walk carrier -- the frozen menu, the four declared counts, the exhaustive search at ''N <= 12'', and the extension routes. Names: balance_table, running_balance_table, proper_divisors, weight, first_column, weight_vector, walk_sums, chains_to, chain_weight, walk_sum_literal, total_walk_sums, table, inversion_sign, table_count_literal, table_count_supported, table_count_elimination, table_count_column_route, nonzero_terms, sections_count, candidate_values, menu, menu_label, search, parse_s2, parse_weight_only, s1b_extension, s2_extension, report |

## Lean source map

Compilation, theorem coverage, and axiom populations must be established by this tree's own verifier. Merely listing a file proves none of them.

- [lean/BalanceCarrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier.lean)
- [lean/BalanceCarrier/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/AxiomReport.lean)
- [lean/BalanceCarrier/Balance.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/Balance.lean)
- [lean/BalanceCarrier/LayerObserver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/LayerObserver.lean)
- [lean/BalanceCarrier/Receiver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/Receiver.lean)
- [lean/BalanceCarrier/WalkCarrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/WalkCarrier.lean)

## Test source map

- [test_balance_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/test_balance_carrier.py): 23 statically named test definitions.
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/test_forbidden.py): 9 statically named test definitions.

## Complete tracked-file inventory

Every file below belongs to this tree at the pinned source snapshot, including evidence and configuration. A filename containing 'receipt', 'verified', or 'proof' is not itself a result.

- [.gitattributes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/.gitattributes)
- [.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/.gitignore)
- [CLAIM_LEDGER.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/CLAIM_LEDGER.md)
- [PREDICTIONS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/PREDICTIONS.md)
- [PROMPT.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/PROMPT.md)
- [SOURCE_MANIFEST.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/SOURCE_MANIFEST.json)
- [STATUS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/STATUS.md)
- [growth_checkpoints.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/growth_checkpoints.py)
- [layer_observer.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/layer_observer.py)
- [lean/.gitignore](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/.gitignore)
- [lean/BalanceCarrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier.lean)
- [lean/BalanceCarrier/AxiomReport.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/AxiomReport.lean)
- [lean/BalanceCarrier/Balance.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/Balance.lean)
- [lean/BalanceCarrier/LayerObserver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/LayerObserver.lean)
- [lean/BalanceCarrier/Receiver.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/Receiver.lean)
- [lean/BalanceCarrier/WalkCarrier.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/BalanceCarrier/WalkCarrier.lean)
- [lean/lake-manifest.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/lake-manifest.json)
- [lean/lakefile.lean](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/lakefile.lean)
- [lean/lean-toolchain](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/lean/lean-toolchain)
- [pyproject.toml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/pyproject.toml)
- [receipts/balance_carrier.json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/receipts/balance_carrier.json)
- [receipts/tau.yaml](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/receipts/tau.yaml)
- [register.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/register.py)
- [run_balance_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/run_balance_carrier.py)
- [signed_table.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/signed_table.py)
- [test_balance_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/test_balance_carrier.py)
- [test_forbidden.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/test_forbidden.py)
- [verify_lean.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/verify_lean.py)
- [verify_pins.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/verify_pins.py)
- [walk_carrier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/balance_carrier/walk_carrier.py)

Related: [Evidence and provenance](evidence_and_provenance), [Research verification](research_verification_and_custody), [Open obligations](limitations_and_open_obligations).
