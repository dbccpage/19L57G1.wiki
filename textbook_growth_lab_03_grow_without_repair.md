[Genesis Wiki](Home) · [Growth lab](textbook_growth_lab) · [Growth desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/growth_lab/results.html)

# 03. Grow without changing the views

[Previous](textbook_growth_lab_02_read_the_observations) · [Growth lab](textbook_growth_lab) · [Next](textbook_growth_lab_04_quiet_is_not_finished)

## Predict first

Hold 0, 1, 2, require every distinct pair apart, and supply no views.
Item 4 arrives. How many old demands remain? How many new ones appear?

## Growth has one stated effect

**Growth** adds the new item to the held list. It changes no view,
commitment, budget, or other field. In this example all three old demands
remain, and 4/0, 4/1, 4/2 are new demands. Three becomes six.

Here **fresh** means the new item's label is not already in the held list.

![Three old demands remain and three new demands appear after admitting item 4 without views.](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/growth_lab/figures/01_viewless_growth.svg)

The general source result has this exact shape: after growth, the demand
list consists of the new item's unresolved committed pairs, followed by
the old demands. An old pair's observation answers did not change, so
growth alone cannot resolve its old demand.

## When is the increase exactly the old item count?

The counting theorem uses a fresh item, the `total` commitment, and no
views. Every old entry then supplies one new unresolved committed pair.
In our distinct-item examples, n old items therefore add n demands.

Remove a condition and that conclusion need not hold. Under `empty`,
no pair is required. With views, some new pairs may already be separated.
If the item is not fresh, the freshness argument no longer applies.

## Your turn

We hold only item 0, use view {0,1}, and admit item 4. Under `total`,
how many new pairs are possible, and how many are unresolved? Name the
counting theorem's missing condition.

AuthorityEffect: None. The source proves the stated conditional result;
it does not prove every model of growth must generate n new demands.


---

Source snapshot: [`0b9f6226fcfa`](https://github.com/dbccpage/19L57G1/blob/0b9f6226fcfa1cc82032187cd3a85087c7ec62cb/textbook/growth_lab/03_grow_without_repair.md). Teaching apparatus; `AuthorityEffect: None`.
