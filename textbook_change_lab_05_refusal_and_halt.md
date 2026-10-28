[Genesis Wiki](Home) · [Change lab](textbook_change_lab) · [Passage desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/change_lab/results.html)

# 05. Refusal and halt

[Previous](textbook_change_lab_04_proposal_and_execution) · [Change lab](textbook_change_lab) · [Next: legal histories](textbook_change_lab_06_records_and_histories)

## Two records that can look like “stop”

The passage has separate events for **refusal** and **halt**. Predict
whether they have the same effect on a later funded, permitted repair.

A refusal records a currently active pair. It changes no observation,
retention, protection, budget, or halt flag. It can be recorded even if
a structural repair exists. This kernel's refusal guard requires activity;
it does not additionally require exhaustion of the repair menu.

A halt sets the halt flag. Once halted, this machine leaves every later
event inert. That includes attempts to change its budget or permission.

## Replay the two branches

Start with `[A]`, all pairs protected, B/C active, budget zero, permission off.

| Branch | Later events | Final result |
|---|---|---|
| Record refusal of B/C | Turn permission on; set budget one; append [B] | B/C separates; the old refusal record remains |
| Halt | Attempt those same three events | No later change; B/C is still active |

A stored refusal is a historical record. After the first branch's repair,
the current observation separates B/C even though the refusal register
still mentions it. Re-evaluate the current state rather than reading
the register as a list of current failures.

Halting does not itself resolve a distinction. It stops this transition
system from taking further action under its declared event rules.

## Do not import another kernel's refusal rule

The represented-world model in Unit 45 uses a stronger refusal condition:
its named obstruction includes exhaustive failure of its repair menu.
The [model map](textbook_change_lab_model_map) records that difference. A shared word does
not make the guards identical.

## Your turn

Explain why “a refusal is recorded,” “no repair is available,” and “the
machine is halted” are three different statements. Give the evidence
you would inspect for each in this passage model.

AuthorityEffect: None. Refusal and halt follow their distinct supplied guards.


---

Source snapshot: [`5da344ccaac6`](https://github.com/dbccpage/19L57G1/blob/5da344ccaac64049acc355f79634270d6c712043/textbook/change_lab/05_refusal_and_halt.md). Teaching apparatus; `AuthorityEffect: None`.
