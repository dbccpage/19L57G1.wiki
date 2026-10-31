[Genesis Wiki](Home) · [Map lab](textbook_map_lab) · [Map desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/map_lab/results.html)

# 09. Check the whole history

A **history** is an ordered list of events. **Replay** starts from a
declared state and applies the step rule to each event in order.
An empty history contains no events and ends at its starting state.

Using [the switch table](textbook_map_lab_08_states_and_events), consider this record:

| Before | Event | Claimed after |
|---|---|---|
| 0 | flip | 1 |
| 1 | hold | 1 |
| 1 | flip | 0 |

**Predict:** can you check the record by looking only at its first and
last states? What must you check between them?

<details><summary>Two checks</summary>

Each event must actually take its row's before-state to its after-state.
Also, a row's after-state must be the next row's before-state. Both checks
pass here. A **path of actual steps** records this connected sequence.

</details>

## Equal endpoints do not give equal histories

Starting at 0, both the empty history and “flip, flip” end at 0. Their
event lists differ. Knowing only the endpoints cannot recover which list
was used.

The native theorem goes in a more careful direction: for a fixed start,
replaying a given event list fixes the end. Within its path definition,
paths with the same endpoints and the same events are equal. The phrase
“same events” is an essential hypothesis.

**Try a change:** change the middle row's claimed after-state to 0 while
leaving the event hold. Its before-state is still 1. That row now fails
the table, even though you could write other rows with the old endpoints.

## Joining histories

You can follow one checked history by another when the first end matches
the second start. The combined event list puts the second list after the
first. For example, from 0, “flip” followed from 1 by “hold, flip” gives
“flip, hold, flip.” No event has to be invented at the join.

Continue with [10. Translate each step](textbook_map_lab_10_translate_each_step).
Try the changed examples in [practice](textbook_map_lab_path_practice) before its
[separate answers](textbook_map_lab_path_answers).

AuthorityEffect: None. `native_bridge` claims NB-1 and NB-2 prove the path
and composition statements for deterministic step functions. An inert
event is an actual step here; this alone does not certify that every event
meets the passage's separate acceptance guards.


---

Source snapshot: [`e5d61df13a2c`](https://github.com/dbccpage/19L57G1/blob/e5d61df13a2c51052f5a0a47732b8f620dc9855b/textbook/map_lab/09_check_the_whole_history.md). Teaching apparatus; `AuthorityEffect: None`.
