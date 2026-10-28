[Genesis Wiki](Home) · [Path lab](textbook_path_lab) · [Path desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/results.html)

# 00. Read a graph

[Path lab](textbook_path_lab) · [Next](textbook_path_lab_01_follow_a_walk)

## Predict first

We list four points A, B, C, D and the connections AB, BC, AC, CD, AD.
Is there a connection BD? Does putting B near D on the page supply one?

## Two lists give the graph

A **vertex** is a listed point. An **edge** is a listed connection between
two different vertices. A **graph**, in this lesson, consists of the
vertex list and edge list. We allow at most one edge per unordered pair:
AB and BA name the same connection here.

The positions used to draw the vertices help us read the lists. Moving
a point on the page changes no edge. The length or angle of a drawn line
does not carry an additional measured value in this example.

| Vertex list | Edge list | Absent example |
|---|---|---|
| A, B, C, D | AB, BC, AC, CD, AD | BD |

BD is absent even though B and D are both present. Listing vertices
and listing a connection are different additions.

![Four vertices with AB, BC, AC, CD, AD; no faces are shaded.](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/figures/01_edge_ledger.svg)

## A triangle outline is not yet a face

AB, BC, and AC form an outline. For now we have listed three edges,
not a filled triangular face. The face will need its own record and a
stated admission rule. A picture shaded by an artist would not supply
that record by itself.

## Your turn

Remove AC in the desk. Which edges remain? Have A or C disappeared?
Explain why deleting a connection and deleting its endpoints are different.

AuthorityEffect: None. The finite graph is supplied; the source encoding
stores each edge as an ascending two-vertex list.


---

Source snapshot: [`4b22e6ca5b6d`](https://github.com/dbccpage/19L57G1/blob/4b22e6ca5b6d2c05639f9951ca088515e2386bfa/textbook/path_lab/00_points_and_connections.md). Teaching apparatus; `AuthorityEffect: None`.
