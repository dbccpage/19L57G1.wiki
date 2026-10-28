[Genesis Wiki](Home) · [Path lab](textbook_path_lab) · [Path desk](https://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/results.html)

# 03. Closed does not mean filled

[Previous](textbook_path_lab_02_signed_endpoint_counts) · [Path lab](textbook_path_lab) · [Next](textbook_path_lab_04_a_faces_boundary)

## Predict first

AB, BC, and AC are present. We can walk A → B → C → A, and its endpoint
boundary is zero. Has a triangular face ABC thereby been admitted?

![The green route returns A to B to C to A while the face register stays empty.](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/figures/02_closed_walk.svg)

## A face is additional data

A **triangular face** is a separately listed cell with three different
vertices. Its three edge facets are AB, AC, BC. A **facet** is obtained
by deleting one vertex from the cell's ordered vertex list; for a triangle
these are its three edges.

The **dimension** labels these cell kinds: a vertex has dimension zero,
an edge one, and a triangular face two. It is not a measurement read from
the size of the drawing.

This lab uses the source's declared rule for admitting a face:

1. Its vertex list has exactly three entries in increasing order, with
   no repeated vertex.
2. All three edge facets are already present.
3. This face is not already present.
4. We actually apply the face-admission step.

The first three are the **guard**, the conditions that allow the step.
Meeting them does not perform the step. With no face request, the face
register stays empty even when a closed outline is present.

## A missing edge and a repeated request

Remove AC. Requesting ABC now changes nothing because a facet is absent.
Restore AC and apply the request: ABC is added. Applying the same request
again does not add another copy; the face is already present.

![ABC is now shaded because the guarded face step was applied.](https://raw.githubusercontent.com/wiki/dbccpage/19L57G1/media/path_lab/figures/03_one_face.svg)

The all-zero endpoint tally is neither this guard nor the face register.
It cannot replace the missing admission evidence.

## Your turn

Keep every edge and request only ACD. Which triangle's face is present?
Can ABC still have a closed edge walk while its own face remains absent?

AuthorityEffect: None. The guarded cell step is consumed from LadderGeneral;
it contains no passage budget, observer, or permission field.


---

Source snapshot: [`4b22e6ca5b6d`](https://github.com/dbccpage/19L57G1/blob/4b22e6ca5b6d2c05639f9951ca088515e2386bfa/textbook/path_lab/03_closed_and_filled.md). Teaching apparatus; `AuthorityEffect: None`.
