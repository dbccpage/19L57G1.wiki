[Genesis Wiki](Home) · [Path lab](textbook_path_lab) · [Path desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/results.html)

# 05. Join two faces

[Previous](textbook_path_lab_04_a_faces_boundary) · [Path lab](textbook_path_lab) · [Next](textbook_path_lab_06_conventions_and_scope)

## Predict first

Admit ABC and ACD. Add their signed boundary lists. Which edge occurs
twice, once in each direction?

## Keep the contributions before combining them

| Face | Signed boundary |
|---|---|
| ABC | +AB +BC −AC |
| ACD | +AC +CD −AD |

The two AC contributions cancel: −1 plus +1 gives zero. The remaining
list is **+AB +BC +CD −AD**. It follows the outer route
A → B → C → D → A.

The shared edge still exists in the cell register. Its **coefficient**,
the combined signed count in this particular boundary sum, is zero.
A zero coefficient does not delete an admitted edge.

![Both faces are admitted; AC remains drawn although its combined coefficient is zero.](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/figures/04_two_faces.svg)

A **chain** here is a finite list of cells with integer coefficients.
We formed a two-face chain with coefficient +1 on each face. Taking its
boundary means taking each face's boundary, keeping its coefficient,
and adding the contributions to equal edges.

## Two faces, not a new four-vertex cell

The combined outer route does not admit a square face or a tetrahedron.
The declared triangular cells are ABC and ACD. A four-vertex cell in
this source has a different dimension and its own facet guard.

If one triangle was not admitted, it does not appear in our admitted-face
chain. We may still calculate a candidate's formula, but that calculation
alone supplies no admission record.

![Reversing the second face changes AC's coefficient to minus two without removing either face.](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/figures/05_reversed_face.svg)

In this changed sum, the two AC contributions have equal negative signs.
Merely sharing an edge does not ensure cancellation.

## Your turn

Request both faces but remove BC. Which face request fails? Which face
can still succeed? Compute the boundary of the faces actually admitted.

AuthorityEffect: None. Coefficient cancellation and cell membership are
separate records, checked separately by the desk.


---

Source snapshot: [`4b22e6ca5b6d`](https://github.com/dbccpage/19L57G1/blob/4b22e6ca5b6d2c05639f9951ca088515e2386bfa/textbook/path_lab/05_join_two_faces.md). Teaching apparatus; `AuthorityEffect: None`.
