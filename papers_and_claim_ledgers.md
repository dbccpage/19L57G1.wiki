# Reading papers and claim ledgers

## A productive reading order

1. Read the main paper's experimental boundary and declarations before its result.
2. Read its sections 4–8 for the finite derivation and section 11 for the terminal result.
3. Read section 12's limitations and section 13's comparison/vocabulary scope.
4. Follow the exact claim ID into the ledger, then inspect the Python evidence and Lean statement separately.
5. Check dated corrections and the closeout before repeating a broad headline.

The [complete paper index](files_paper) includes every tracked paper document. The main spine and evidence ledger are [paper.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/paper/paper.md) and [paper_claim_ledger.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/paper/paper_claim_ledger.md).

## The ledger is a join, not a proof engine

A useful row names the claim, classification, assumptions, dependencies, artifact keys or tests, Lean statement, axiom dependence, and falsifier. The repository has explicit historical conformance debt; ratchets prevent some gaps from growing, not prove the legacy population complete.

The evidence resolver checks that cited names resolve. It cannot determine that the theorem's binders and hypotheses support the sentence. A short unqualified theorem name can have resolution ambiguities; a theorem label without evidence must not be upgraded just because the resolver accepts the row.

## Related investigations

| Reading track | Paper documents | Questions to carry into review |
| --- | --- | --- |
| Candidate choice | `candidate_measure_space.md`, `representative_selection.md`, `cost_bill.md` | Which grammar and measure? Are all ties retained? |
| Primitive difference | `primitive_difference.md`, `primitive_difference_map.md`, `difference_interface.md` | Which candidate notion and protection assumptions? |
| Passage and progress | `primitive_difference_passage.md`, `represented_progress.md`, `refusal_as_difference.md` | Does a response exist, get proposed, or actually execute? |
| Representation and control | `primitive_interpreter_boundary.md`, `primitive_controller_universality.md` | Which fixed interpreter and representation class? |
| Native completion | `native_derivation_map.md`, `native_derivation_completion.md` | Does “complete” mean the declared graph only? |
| Contact | `primitive_difference_contact.md`, `weight_profile_contact.md`, `bridge_provenance.md` | Is a correspondence proved or merely supplied/observed? |

All names above resolve in [Paper files](files_paper); the grouping is a reading aid, not a new classification of theorem strength.

## Corrections take work off the claim, not off the evidence standard

`paper_change_log.md` preserves material revisions. `pr11_correction_ledger.md` is a worked narrowing of earlier claims. The later [Section 3 correction record](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/section3_claim_corrections.md) explicitly retracts broad readings of higher cells, self-prediction, codecs, physics-flavored calculations, and pipeline integration. Use the corrected scope, not an older title.

Research trees often use uppercase `CLAIM_LEDGER.md`, lowercase variants, or several reports. Their Wiki references list actual files without assuming one naming convention. [Evidence graph](research_evidence_graph) is a source/evidence index with its own frozen population; an import edge there is not a semantic bridge.
