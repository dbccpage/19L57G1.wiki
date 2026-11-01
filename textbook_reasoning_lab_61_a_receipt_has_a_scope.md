[Genesis Wiki](Home) · [Reasoning lab](textbook_reasoning_lab) · [Claim desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/reasoning_lab/results.html)

# 61. A receipt has a scope

The Python guard can return a receipt containing the formula, observer
names, before/after values and a refusal label. It also stores a
**checksum**: a string calculated from those recorded fields.

| Operation on a receipt | Does its checksum check pass? |
|---|---|
| Keep fields and their calculated checksum | Yes |
| Change a verdict field but retain the old checksum | No |
| Change that field and calculate a new checksum | Yes |

<details><summary>Predict: does the last “yes” establish that the changed verdict is true?</summary>

No. It establishes agreement between the supplied fields and their
calculated checksum. It does not compare those fields with the model or
with a physical observation.

</details>

## Attach the right claim to the check

Checksum verification can detect a field change relative to an unchanged
stored checksum. A separately trusted earlier checksum can support a
comparison with that earlier record. The receipt's own checksum alone
does not identify its author or prove its assertions.

Even a refusal label needs interpretation. In Lesson 60, a true starting
claim becomes false after removing a fact. The guard's receipt labels
the result with a negative verdict. Keep the before value, changed
input and guard policy visible; do not translate that label into “the
starting claim was disproved.”

The Lean refusal receipt has different fields and no checksum field.
Its state-retention theorem concerns its defined execution rule. It is
not a proof of the Python checksum procedure, callback purity, or an
empirical truth claim.

Try the [changed practice](textbook_reasoning_lab_semantics_practice) before the
[separate answers](textbook_reasoning_lab_semantics_answers). Optional
[source details](textbook_reasoning_lab_semantics_sources) name the exact implementations
and checks. Return to the [Reasoning hub](textbook_reasoning_lab) when finished.

AuthorityEffect: None. Receipt integrity within its declared field comparison.


---

Source snapshot: [`c72e7de530c8`](https://github.com/dbccpage/19L57G1/blob/c72e7de530c8e94be3fdf7294b9247d7b1f517d5/textbook/reasoning_lab/61_a_receipt_has_a_scope.md). Teaching apparatus; `AuthorityEffect: None`.
