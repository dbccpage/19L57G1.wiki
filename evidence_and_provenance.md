# Evidence, provenance, and claim strength

## Ask five questions of every result

1. **Which object?** Name the carrier, state representation, events, observer, and candidate grammar.
2. **Which assumptions?** Distinguish supplied inputs and declarations from derived facts.
3. **Which population?** Specify files, modules, declarations, branches, or cases actually checked.
4. **Which snapshot?** Bind the source SHA, pinned blobs, and evidence bytes.
5. **Which conclusion?** State exactly what the check supports and what remains OPEN.

## Different evidence answers different questions

| Evidence | Supports | Does not support by itself |
| --- | --- | --- |
| SHA-256 or Git object ID | Identity of referenced content | Truth or completeness of that content |
| Deterministic regeneration | Same output for the declared inputs and procedure | Correctness of an unverified mathematical model |
| Passing tests | Those cases and checks ran successfully | Every possible input, or a Lean refinement theorem |
| Coverage threshold | Execution coverage over a configured source population | Adequacy of assertions or correct population selection |
| Lean theorem | Exact elaborated statement under its hypotheses and axioms | A broader prose headline or Python implementation |
| Resolved ledger citation | Named evidence exists in the resolver's population | Semantic entailment of the sentence |
| Pin verifier | Sources match the named provenance policy | That the pinned source is current or logically correct |
| Import/reference edge | A source dependency or mention | A faithful translation or observation-preserving bridge |
| Author approval | The specific authorized act or disposition | A mathematical theorem |

## Snapshot drift is not always custody failure

The current contract distinguishes a historical snapshot's blob identity from the present tree. A pinned source can legitimately have moved at HEAD while the historical research receipt remains intact. Some verifiers report this as `DRIFT`; `--require-current` restores a stricter question where implemented. A tree's own governing input may have a different strict policy. Read that verifier, not a generic assumption about every manifest.

## Evidence graph

The [evidence graph reference](research_evidence_graph) describes a consumer built over a frozen source population. It retains source spans and digests rather than copying prose as freshly endorsed claims. Its coverage of every source block is **inventory completion**, not proof that every headline matches evidence. Unresolved counts include historical and apparatus text and are not a count of false mathematical claims.

## How this Wiki uses evidence

Source links are commit-pinned. Automatic reference tables report syntax and tracked paths. The Wiki's [review record](review_scope_and_findings) names its actual checks and explicitly separates historical source receipts from fresh documentation checks. Nothing here changes a source claim's classification or adds a new development gate.

Sources: [source contract](source_contract), [research pin scope](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/research_pin_scope.md), [evidence graph source](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/evidence_graph/README.md).
