[Genesis Wiki](Home) · [Map lab](textbook_map_lab) · [Map desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/map_lab/results.html)

# 05. Refine the input or weaken the question

[Previous](textbook_map_lab_04_pair_the_questions) · [Map lab](textbook_map_lab) · [Next](textbook_map_lab_06_unique_on_the_image)

## Predict first

Triangle is blocked when only blue is kept. Compare these proposed fixes:
keep another copy of blue; keep triangle too; ask a constant question
that returns Yes on every card.

## Three different changes

Keeping a second copy of blue gives the patterns (Yes, Yes) and (No, No).
A/B remain together, so the same triangle conflict remains.

Keeping triangle alongside blue separates all four cards. It adds a
new distinguishing answer to the input and resolves the recovery task.

Requesting “always Yes” can be answered even with no kept questions.
It asks a weaker question. Its success does not mean we recovered triangle.

| Change | What it supplies |
|---|---|
| Duplicate an existing answer | A longer record with the same distinctions |
| Add a question that splits a conflicting class | A finer recorded distinction |
| Replace the requested question by a constant | An easier, different task |

An encoding computed only from the old record cannot distinguish two
items that have exactly the same old record. The encoding receives the
same input in both cases. Reformatting an answer does not create a new test.

## Your turn

Suppose an application needs both color and shape, but its record keeps
only color. Explain the difference between adding a shape observation
and changing the requested report to mention only color.

AuthorityEffect: None. All information comparisons are relative to the
declared questions; no absolute measure of physical information is supplied.


---

Source snapshot: [`66eb5848e4d1`](https://github.com/dbccpage/19L57G1/blob/66eb5848e4d1a703f27690548cf9acccf8c938a8/textbook/map_lab/05_change_the_right_thing.md). Teaching apparatus; `AuthorityEffect: None`.
