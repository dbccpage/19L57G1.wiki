# Python module reference

Source snapshot: [`85a83ae7ce64`](https://github.com/dbccpage/19L57G1/commit/85a83ae7ce64dc2123ff218568a4ecd37e566d33), reviewed 2026-10-23. This is a source reference, not a new execution receipt or theorem certification. [Review scope](review_scope_and_findings).

This reference reads every tracked module directly under `code/derivation/`. Function and class names are extracted from syntax. Descriptions are attributed module docstrings, not fresh mathematical conclusions. [Kernel guide](admission_kernel) explains the six central modules.

## __init__

[code/derivation/__init__.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/__init__.py)

> Finite reference model for the greenfield derivation.

| Public definition | Kind | Source documentation |
| --- | --- | --- |

## apartness

[code/derivation/apartness.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py)

> Deterministic mirror of ``lean4/Derivation/Apartness.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [all_relations](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L19) | function | See signature and implementation. |
| [is_irrefl](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L27) | function | See signature and implementation. |
| [is_symm](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L31) | function | See signature and implementation. |
| [is_cotrans](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L35) | function | See signature and implementation. |
| [is_apart](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L40) | function | See signature and implementation. |
| [indist](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L44) | function | See signature and implementation. |
| [indist_is_equivalence](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L48) | function | See signature and implementation. |
| [equivalence_theorem_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L59) | function | Mirror of ''indist_equivalence'': on every relation of every carrier up to the bound, positive apartness makes indistinguishability an equivalence. |
| [insufficiency_countermodels](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L68) | function | The three countermodels with minimality checks. |
| [sym_closure](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L99) | function | See signature and implementation. |
| [orientation_separation](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L103) | function | See signature and implementation. |
| [all_endofunctions](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L115) | function | See signature and implementation. |
| [preserves_oriented](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L119) | function | See signature and implementation. |
| [preserves_apart](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L123) | function | See signature and implementation. |
| [operation_censuses](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/apartness.py#L127) | function | The exact preservation censuses: on the two-point carrier the oriented preservers are exactly the identity and the apartness preservers exactly the identity and the swap; on larger carriers the free points contribute the ''n^(n-2)'' factor. |

## attachment_ladder

[code/derivation/attachment_ladder.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py)

> Deterministic mirror of ``lean4/Derivation/Attachment.lean`` and
> ``lean4/Derivation/LadderGeneral.lean`` (repaired pass).

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [lawful_to](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L53) | function | The lawfulness certificate, checked over the used range — the Python analogue of ''LawfulPolicy.lawful''. |
| [par](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L59) | function | The parent of child ''k + 1'' — the choice itself, unrewritten (callers hold a ''lawful_to'' certificate). |
| [clamped_par](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L65) | function | The retired clamp, kept only as the countermodel's exhibit. |
| [bad_choice](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L71) | function | An illegal, unclamped choice: parent ''i + 7'' — never represented. |
| [clamp_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L77) | function | The clamp silently rewrote the illegal choice into the root's choice; the repaired path refuses instead. |
| [attach_checked](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L88) | function | Checked attachment: extend at a represented parent on a live state, or return the typed refusal record. |
| [fresh_tok](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L102) | function | The canonical fresh token: one past the maximum admitted token (zero on the empty carrier). |
| [up_block](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L108) | function | The declared one-edge block at parent POSITION ''p'': admit the fresh TOKEN (creating position ''len(occ)''), then assert, retain, protect the parent edge on positions. |
| [up_family](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L117) | function | One block per represented parent — the complete family of the declared grammar, never a selection. |
| [length_not_fresh_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L123) | function | On the lawful non-initial carrier ''(1, 2)'' the old length-as-token block collides (dedup silences it, no extension); the canonical fresh token is 3 and the repaired block extends strictly. |
| [attach_block](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L144) | function | See signature and implementation. |
| [attach_hist](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L150) | function | See signature and implementation. |
| [tree_at](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L157) | function | See signature and implementation. |
| [tree_state](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L161) | function | See signature and implementation. |
| [path_pol](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L168) | function | See signature and implementation. |
| [star_pol](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L172) | function | See signature and implementation. |
| [zigzag_pol](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L176) | function | An arbitrary further policy (deterministic pseudo-shape), lawful without clamping. |
| [is_tree](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L182) | function | Unique ascending parent per non-root vertex, all reach 0. |
| [tree_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L202) | function | See signature and implementation. |
| [undirected](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L232) | function | See signature and implementation. |
| [isomorphic_undirected](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L236) | function | See signature and implementation. |
| [shape_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L247) | function | See signature and implementation. |
| [up_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L264) | function | See signature and implementation. |
| [act](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L297) | function | The genuine positional renaming action: the token at old position ''i'' moves to position ''perm[i]''; every relational store and column is renamed by ''perm''. |
| [renaming_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L327) | function | Equivariance over the FULL permutation group on the sample carriers, and the two required countermodels. |
| [store_automorphisms](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L374) | function | Permutations of positions fixing the ORIENTED stores setwise (occurrence tokens follow positions in the drivers here). |
| [parent_orbits](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L392) | function | Orbits of parent choices under the store automorphisms — orbit-valued choices where symmetry remains. |
| [facets](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L414) | function | See signature and implementation. |
| [asc](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L418) | function | Strict ascent — excludes repeated vertices. |
| [shell_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L423) | function | The repaired guard: exact arity, strict ascent, complete unfilled boundary. |
| [shell_n_legacy](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L432) | function | The retired guard: no well-formedness conjunct — kept only as the countermodel's exhibit. |
| [step_v](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L442) | function | See signature and implementation. |
| [step_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L450) | function | See signature and implementation. |
| [wf_complex](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L458) | function | Well-formedness: every admitted cell has exact arity and strict ascent — the replayed invariant. |
| [pseudo_cell_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L465) | function | The required countermodel: with one vertex admitted, the LEGACY guard accepts the repeated-vertex list ''[0, 0]'' as a 1-cell; the repaired guard refuses it and the step is inert. |
| [combs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L478) | function | All (m+1)-vertex ascending cells over the first n vertices. |
| [full_shell_complex](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L491) | function | Replay the complete complex on ''n'' vertices up to dimension ''n-1'', optionally with the top cell. |
| [sgn](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L505) | function | See signature and implementation. |
| [bd_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L509) | function | See signature and implementation. |
| [push_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L514) | function | See signature and implementation. |
| [coeff_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L519) | function | See signature and implementation. |
| [d2_zero_dim](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L524) | function | See signature and implementation. |
| [ladder_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/attachment_ladder.py#L530) | function | See signature and implementation. |

## boundary_cancellation

[code/derivation/boundary_cancellation.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py)

> Deterministic mirror of ``lean4/Derivation/BoundaryCancellation.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [erase_idx](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L62) | function | Mirror of ''List.eraseIdx'': deleting an out-of-range position is the identity. |
| [sgn](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L70) | function | The DECLARED alternating sign. |
| [asc](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L75) | function | Strict ascent — excludes repeated vertices. |
| [facets](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L80) | function | See signature and implementation. |
| [bd_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L84) | function | See signature and implementation. |
| [push_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L88) | function | See signature and implementation. |
| [coeff_n](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L92) | function | See signature and implementation. |
| [bd_no_sign](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L96) | function | The signless boundary: same facets, every coefficient 1. |
| [push_no_sign](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L101) | function | See signature and implementation. |
| [dterm](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L105) | function | The signed contribution of the ordered deletion pair ''(i, j)''. |
| [swap_pair](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L115) | function | The deletion-order involution on the index rectangle ''{(i, j) : i < n, j < n - 1}'': the pair naming the same codimension-two face by the other deletion order. |
| [rectangle](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L124) | function | The index set of the double sum. |
| [involution_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L129) | function | The involution is a fixed-point-free, face-preserving, sign-reversing bijection of the index rectangle. |
| [erase_swap](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L151) | function | The pairing identity: for ''a < b'' the two deletion orders give the same codimension-two face. |
| [sgn_cancel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L158) | function | The sign cancellation for ''a < b''. |
| [rect_sum](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L163) | function | The double sum over ordered deletion pairs. |
| [pairs_cancel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L170) | function | Every unordered position pair contributes zero at ''tau''. |
| [support](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L177) | function | The presentations occurring in a chain, deterministically ordered. |
| [control_tau](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L183) | function | A presentation guaranteed absent from the composite's support: the vanishing must hold there too, trivially. |
| [cell_cancels](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L189) | function | The composite boundary vanishes at EVERY presentation: at every element of the support, at every facet, and at a control presentation outside the support. |
| [cell_rect_identity](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L198) | function | The composite's coefficient IS the rectangle double sum. |
| [cell_pairs_cancel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L205) | function | See signature and implementation. |
| [erase_inj](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L214) | function | Distinct positions give distinct facets.  True for ascending cells (''eraseIdx_inj_of_asc''); false for repeated-vertex lists. |
| [codim2_distinct](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L222) | function | Distinct unordered position pairs give distinct codimension-two faces, so the pairing is a perfect matching on faces. |
| [slot_multiplicity](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L231) | function | How many ordered deletion pairs land in the coefficient slot of ''tau''.  Exactly two for a codimension-two face of an ascending cell. |
| [codim2_faces](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L240) | function | See signature and implementation. |
| [perfect_matching](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L246) | function | Every codimension-two face of an ascending cell collects exactly the two cancelling terms — no third term in its slot. |
| [ascending_cells](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L256) | function | All strictly ascending ''dim''-cells whose vertices are drawn from the first ''max_vertices'' numerals. |
| [cancellation_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L262) | function | See signature and implementation. |
| [rename](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L325) | function | See signature and implementation. |
| [monotone_rename](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L329) | function | A strictly monotone renaming of vertices. |
| [swap01](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L334) | function | An INJECTIVE but non-monotone renaming: it destroys strict ascent, and the vanishing survives anyway. |
| [renaming_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L344) | function | See signature and implementation. |
| [signless_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L383) | function | Without the DECLARED alternating sign there is no cancellation: on every ascending cell below, the signless composite is nonzero at some face while the signed composite vanishes everywhere. |
| [illformed_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/boundary_cancellation.py#L423) | function | Stated exactly, because the expected failure does NOT occur.  What fails is DISTINCTNESS (two positions give one facet; the coefficient slot of ''(0,)'' collects four ordered pairs instead of two) and the boundary chain is degenerate (the facet ''(0, 1)'' has boundary coefficient zero).  What does NOT fail is the coefficientwise composite: it still vanishes, because the pairing argument never needed distinctness. |

## bridge

[code/derivation/bridge.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py)

> The bridge: provenance of the primitive-difference ingredients.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [event_alphabet](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L39) | function | The declared finite event alphabet: supplies and admissions of the given tokens, one binary form, and every binary instance over the first ''n_max'' datum indices. |
| [occurrence_step](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L54) | function | The occurrence-admission variant: datum admission always appends, occurrences distinguished only by metatheoretic position (the token is repeated verbatim). |
| [StateClass](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L66) | class | See signature and implementation. |
| [classify](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L85) | function | Shape of a reached state relative to the target object. |
| [reachable_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L108) | function | Breadth-first reachability over the event alphabet: every regime reachable within ''max_events'' admissible events, with its minimal event count.  Deterministic order. |
| [scenario_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L145) | function | See signature and implementation. |
| [equivariant_scan](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L184) | function | All 16 relations on the two-element carrier: the swap-invariant ones, and among those the irreflexive-as-fact inhabited ones — exactly the symmetric pair (echo of the Lean equivariance obstruction). |
| [provenance_table](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/bridge.py#L210) | function | The assembled per-ingredient provenance verdicts.  Statuses cite the Lean theorems (paper section references in ''paper/bridge_provenance.md''). |

## candidates

[code/derivation/candidates.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py)

> Candidate one-step augmentations (deltas), cost measures, and minimum
> valid responses to a separation requirement.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [NewDatum](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L63) | class | See signature and implementation. |
| [NewForm](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L68) | class | See signature and implementation. |
| [NewInst](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L73) | class | See signature and implementation. |
| [NewRuleAll](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L79) | class | See signature and implementation. |
| [item_key](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L87) | function | Deterministic sort key giving the canonical item order: data, forms, rules, instances. |
| [canonical_delta](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L99) | function | See signature and implementation. |
| [mu1](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L103) | function | See signature and implementation. |
| [mu2](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L107) | function | See signature and implementation. |
| [delta_events](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L114) | function | Translate a canonical delta into admission events.  Fresh data receive tokens ''w<index>'' where the index is the datum's admission position; indices increase strictly along any history, so the tokens are unique. |
| [apply_delta](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L135) | function | Apply a delta; raises ''AdmissionError'' when ill-formed. |
| [Bounds](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L141) | class | Declared finite bounds of the candidate space. |
| [NodeView](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L155) | class | Precomputed observation data for one base regime. |
| [profile_additions](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L177) | function | Profile additions per datum index caused by ''delta''.  Returns ''(additions, n_total)''.  Correctness relies on the base regime having no uniform rules (enforced by ''NodeView.of''): every context that mentions a datum or form introduced by the delta is derivable only via instances or rules of the delta itself. |
| [response_valid_fast](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L224) | function | Fast check: does the delta separate the target while preserving every previously imposed requirement? |
| [response_valid_naive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L245) | function | Reference check: full recomputation via replay.  Raises on ill-formed deltas. |
| [iter_cost1_items](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L260) | function | All single items over the base regime, in deterministic order. |
| [iter_cost2_deltas](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L276) | function | Pruned two-item deltas (see module docstring for the lemmas).  Shapes: (NewForm, NewInst on the new form), (NewDatum, NewInst mentioning the new datum), and (NewInst, NewInst) where at least one instance mentions a member of the target pair. |
| [iter_full_deltas](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L317) | function | Unpruned enumeration of every well-formed delta of the given item count (0, 1, or 2).  Used by cross-check tests to certify the pruned enumeration; deliberately brute force. |
| [MinResponses](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L359) | class | All minimum valid responses under a measure, before the isomorphism quotient.  ''cost'' is the measure value attained; ''complete_within'' records the declared bound. |
| [min_responses](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/candidates.py#L370) | function | Minimum valid responses to ''Separate(target)'' within the declared bounds, or ''None'' when no valid delta of at most ''max_items'' items exists.  ''measure'' is ''"mu1"'' or ''"mu2"''.  Iteration is by item count; for ''mu2'' the valid deltas at the first successful item count are refined by new-form arity sum (lexicographic order makes this exact). |

## completion

[code/derivation/completion.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py)

> Ultra closure run, Stage I: theorem inventory and dependency graph.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [lean_source](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L155) | function | Read one immutable Lean source once per inventory process. |
| [ledger_claim_blocks](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L161) | function | Split the immutable claim ledger once per inventory process. |
| [exported_final_counts](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L168) | function | Count exported theorem final components for shorthand resolution. |
| [parse_axiom_reports](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L177) | function | One record per exported theorem: qualified name and axiom set. |
| [declared_splits](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L202) | function | Candidate (namespace, declared-name) pairs: a theorem may be declared with a dotted name inside a shorter namespace (e.g. ''theorem Renaming.f_inj'' inside ''namespace Attachment''). |
| [source_module](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L213) | function | The Lean file that declares the theorem (searched, not guessed). |
| [extract_statement](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L229) | function | The statement text from the source, up to the proof marker. |
| [qualified_reference_pattern](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L248) | function | Match qualified names and only known theorem-result members. |
| [lean_module_code](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L326) | function | Comment- and string-free code for one immutable Lean module. |
| [consuming_modules](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L398) | function | Every other module containing a resolved theorem reference. |
| [citing_claims](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L415) | function | Ledger claim IDs with qualified or unique backticked references. |
| [classify](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L881) | function | See signature and implementation. |
| [inventory](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L898) | function | See signature and implementation. |
| [dependency_graph](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1171) | function | See signature and implementation. |
| [fresh_name](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1208) | function | Canonical numeral: a priced import of arithmetic and ordering. |
| [tower_block](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1213) | function | See signature and implementation. |
| [aug_family](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1219) | function | See signature and implementation. |
| [close_blocks](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1223) | function | See signature and implementation. |
| [next_family](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1234) | function | See signature and implementation. |
| [tower_gen](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1243) | function | See signature and implementation. |
| [protocols_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1257) | function | G0-G2: the driver reproduces the previously supplied stream; families are complete and tie-retained; the stop outcome is the empty family. |
| [all_descs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1311) | function | See signature and implementation. |
| [interp_step](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1320) | function | Nat-domain guards are unconditional: a disabled guard toggle never licenses a negative state, matching the Lean carrier (where negatives are unrepresentable) for every constitution descriptor. Budget decrements saturate at zero (''max(0, budget - 1)''), matching Lean ''Nat'' subtraction exactly — the gateBudget toggle only controls whether a zero budget blocks the event, never whether the decrement may underflow (PR #12 correction C10). |
| [probe_results](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1393) | function | See signature and implementation. |
| [compliant](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1399) | function | See signature and implementation. |
| [cost_capabilities](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1403) | function | See signature and implementation. |
| [cost_lex](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1407) | function | See signature and implementation. |
| [minimality_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1411) | function | See signature and implementation. |
| [countermodels_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/completion.py#L1443) | function | The failed-bridge countermodels of the dependency graph, plus the run-level separations, with their evidence handles. |

## compression

[code/derivation/compression.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py)

> Deterministic mirror of ``lean4/Derivation/Compression.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [all_functions](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L39) | function | All functions from ''range(n)'' to ''range(m)'', as tuples. |
| [all_families](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L44) | function | All ordered families of at most ''max_size'' questions. |
| [sig_list](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L53) | function | The answer signature of ''x'' under ''Q'', in family order. |
| [sig_eq](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L58) | function | Agreement of ''x'' and ''xp'' on every question of ''Q''. |
| [adequate](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L63) | function | Points of ''D'' merged by ''p'' agree on every question. |
| [fiber_constant](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L70) | function | The fibers of ''p'' over ''D'' are ''q''-constant. |
| [valid_factor_maps](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L77) | function | All maps on the ''p''-image of ''D'' (into ''range(m)'') factoring ''q'' through ''p''.  Off-image values never constrain the factoring equations, so this search is exhaustive for the mirrored statement. |
| [factors_on](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L93) | function | ''q'' factors through ''p'' on ''D'' (brute-force search). |
| [first_with_sig](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L98) | function | First element of ''D'' with signature ''s'' (''0'' if none, mirroring the Lean ''getD 0'' default). |
| [p_quotient](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L107) | function | The signature quotient presentation: each point of ''D'' goes to the first element of ''D'' carrying the same signature. |
| [injective_on](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L113) | function | ''p'' is injective on ''D''. |
| [splits_at](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L120) | function | The class of ''x'' splits under the enlargement ''Qp''. |
| [sig_determined](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L126) | function | ''q'' is a function of the ''Q''-signature on ''D''. |
| [realized_sigs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L134) | function | The distinct signatures realized on ''D'', in first-occurrence order. |
| [digests](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L145) | function | All digest questions ''x -> f(sig(x))'' for ''f'' into ''range(m)'': every hash or replay record of the existing answers is one of these. |
| [partition_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L157) | function | The signature classes of ''D'', sorted by least member. |
| [class_count](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L165) | function | The number of distinct signatures on ''D''. |
| [factorization_iff_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L172) | function | Mirror of ''factors_iff_fiberConstant'': over every domain, presentation, and question within bounds, factoring is exactly fiber-constancy. |
| [factor_unique_on_image_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L185) | function | Mirror of ''factor_unique_on_image'': any two factoring maps agree on the image of the domain. |
| [off_image_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L199) | function | Mirror of ''factor_not_unique_off_image'': on ''D = [0]'' with identity presentation and question, two factoring maps agree on the image ''{0}'' but differ at the off-image value ''1''. |
| [sig_iff_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L219) | function | Mirror of ''sigEq_iff_sigList'': family agreement is exactly signature equality. |
| [quotient_exact_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L234) | function | Mirror of ''pQ_exact'': the fibers of the quotient over ''D'' are exactly the signature classes. |
| [quotient_adequate_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L250) | function | Mirror of ''pQ_adequate''. |
| [quotient_coarsest_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L261) | function | Mirror of ''pQ_coarsest'': the quotient factors through every adequate presentation (checked both as fiber-constancy and by explicit factor search; quotient values lie in ''range(n)''). |
| [descent_witnessed_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L281) | function | Mirror of ''descent_witness'': whenever a presentation merges a separated pair, some declared question answers differently on the pair and is not fiber-constant. |
| [descent_instance_count](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L300) | function | Number of merged-but-separated instances checked above. |
| [enlargements](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L317) | function | All pairs ''(Q, Q + R)'' with ''\|Q\| <= max_family'' and ''\|R\| <= 1''. |
| [enlarge_refines_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L330) | function | Mirror of ''enlarge_refines'': agreement on the enlarged family implies agreement on the old one. |
| [split_characterization_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L344) | function | Mirror of ''splits_iff_new_separator'': a class splits exactly when the enlarged family carries a separator across an old agreement. |
| [split_count](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L362) | function | Number of (enlargement, point) split instances in bounds. |
| [absolute_adequacy_iff_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L375) | function | Mirror of ''absolute_adequacy_iff_injective'': adequacy for every family in the declared enumeration (codomain up to ''max_m'', which contains the indicator questions used by the Lean proof) is exactly injectivity on the domain. |
| [dup_no_refine_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L393) | function | Mirror of ''dup_no_refine'': duplicating the family separates nothing new. |
| [digest_no_refine_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L407) | function | Mirror of ''postcompose_no_refine'': appending any digest of the existing answers separates nothing new. |
| [separator_required_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L422) | function | Mirror of ''refine_requires_separator'': whenever a class splits, the enlarged family contains a question that is not signature-determined on the domain. |
| [class_bound_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L439) | function | Mirror of ''refine_bounded'': the class count never exceeds the domain length. |
| [class_pos_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L451) | function | Mirror of ''classCount_pos'': at least one class on a nonempty domain. |
| [strict_split_increases_exhaustive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L463) | function | Mirror of ''strict_split_increases'': an enlargement that splits some class strictly increases the class count. |
| [countermodel_instances](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/compression.py#L480) | function | Mirrors of ''refinement_not_unique'' and ''refinement_tie'': on ''D = [0,1,2]'' from the empty family, the indicator enlargements of ''0'' and of ''1'' both split the single class, have equal cost (one question each), and induce different class structures — the tie is recorded, neither is unique-minimum. |

## controller_category

[code/derivation/controller_category.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py)

> Deterministic mirror of ``lean4/Derivation/ControllerCategory.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [all_kinds](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L49) | function | The complete enumeration (mirrors ''allKinds'': first field varies slowest, fields in ''KIND_NAMES'' order). |
| [full_without](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L55) | function | The all-on controller with exactly one kind disabled. |
| [enabled](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L68) | function | Whether the controller enables the event (Lean ''enabled''). The assertion event is supply-side grammar, present in every controller of the declared class: the class toggles the ten response/administrative kinds, not the supply of differences. |
| [interp_k](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L81) | function | The controlled interpreter (Lean ''interpK''): enabled events execute the sealed step; disabled events are inert. |
| [replay_k](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L87) | function | See signature and implementation. |
| [response_live](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L93) | function | Syntactic two-rule support (Lean ''ResponseLiveB''): both response executors and the funding kind enabled. |
| [behavior_signature](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L128) | function | The controller's behavior on the declared basis. |
| [live_behavior_classes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L134) | function | Number of behaviorally distinct live controllers on the declared basis. |
| [ps_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L144) | function | See signature and implementation. |
| [kind_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L157) | function | See signature and implementation. |
| [event_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L161) | function | See signature and implementation. |
| [response_kind_countermodels](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L187) | function | The three per-kind countermodels (Lean ''dead_without_*''): disabling one response kind alone kills the resolution path on a state where that kind is load-bearing, over the exact battery the driver emits — and the all-on controller resolves each state. |
| [nonuniqueness_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L214) | function | Two live controllers, identical on every refusal-free basis cell, distinct on a refuse event at a certified obstruction (Lean ''nonrefuse_agree'' / ''refuse_distinguishes''). |
| [category_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L243) | function | The constant-simulation record: the target side of the commutation square is inert on halted states for every event of the declared battery; the source side of a constant map holds identically.  Two distinct halted states give two distinct simulations between every ordered pair of controllers. |
| [has_dup](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L268) | function | Mirror of ''hasDup'': some element recurs. |
| [erase_ref](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L273) | function | Mirror of ''eraseRef''. |
| [twist_ref](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L278) | function | Mirror of ''twistRef'': a step-invariant refusal store. |
| [twist_f](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L283) | function | Mirror of ''twistF'': the invariant-twisted strict simulation. |
| [strict_refinement_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L298) | function | The strict refinement: constants excluded, erasure and the invariant twist both strict, distinct off the orbit, equal on the reachable orbit (Lean ''strict_not_unique'' / ''strict_agree_on_reachable''). |
| [controller_category_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/controller_category.py#L334) | function | The full artifact payload. |

## diff_interface

[code/derivation/diff_interface.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py)

> Computational mirror of the native primitive-difference interface.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [cview](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L43) | function | See signature and implementation. |
| [active_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L47) | function | Ordered retained, protected, observer-zero pairs: the declared measure counts these. |
| [measure](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L58) | function | See signature and implementation. |
| [swap_top](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L62) | function | See signature and implementation. |
| [tower_demand_support](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L66) | function | Finite evidence enumerating the map-saturated demand predicate.  The abstract interface uses a predicate; this sorted list is only the deterministic concrete witness used for checking and export. |
| [tower_round](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L78) | function | One pipeline round: closed stage -> bare reflection (stale observer) -> active obstruction -> map-saturated closure -> next closed stage. |
| [tower_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L107) | function | See signature and implementation. |
| [drive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L126) | function | Return the terminal state and preserve any proposal payload. |
| [tower_next](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L142) | function | See signature and implementation. |
| [fuel_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L151) | function | Termination with fuel exceeding the declared measure, per pre-closure stage of the tower. |
| [bool_views](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L177) | function | All observers of the bounded grammar: Boolean views of the three protected points, as value tuples. |
| [bool_grammar_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L183) | function | Exhaustive over the grammar: every view (hence every in-grammar replacement view) leaves an active obstruction among three protected points.  Proposal data is available, but no decision procedure is claimed here. |
| [obstruction_active](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L215) | function | Compute the three-conjunct activity definition used by the report. |
| [countermodel_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/diff_interface.py#L220) | function | The five separations.  ''zero'' records observer-blindness on a distinct pair.  Every row records an unprotected stage and computes activity from the three conjuncts rather than storing the result. |

## engine

[code/derivation/engine.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py)

> Challenges 0-3, the autonomous challenge generator, and the branch tree.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [Reading](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L85) | class | See signature and implementation. |
| [delta_label](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L111) | function | Deterministic neutral label for a response delta. |
| [challenge0_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L134) | function | Initial inscription, no object-language operation or transition rule.  Facts (each a deterministic computation; theorem-level versions are in the Lean development):  *supply alone does not change the admitted state;* with nothing admitted there are no contexts, no derivable judgment   instances, and no internally observable anything; * no successor is internally forced: the admitted state has no rules,   and every state change in the model factors through an external   admission event. |
| [challenge1_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L168) | function | Supply of <a>: separate supply, admission, observation.  The sub-reading (admit <a> at supply time or not) provably converges at Challenge 2 close because admission dedups on presentation identity; the convergence is computed here. |
| [challenge2_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L200) | function | Both wholes supplied and retained.  What changed by admission and what remains internally unavailable. |
| [challenge3_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L230) | function | Required separation of <a> and <ab>.  Declared meaning of internal separability: behavioral separation by positive derivability -- there is a context whose plugging is derivable for one datum and not the other (profiles differ). |
| [delta_json_items](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L301) | function | See signature and implementation. |
| [closure_challenge_orbits](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L335) | function | The declared pair-separation closure policy: one representative (least member) per automorphism orbit of the collapsed pairs, or the empty tuple at the fixpoint (every pair separated).  Token-blind by construction: the computation never reads ''r.data'' entries, only structural indices (verified by test against renaming). Equivariant by construction: renaming the regime by any bijection maps the challenge set onto the corresponding challenge set, so isomorphic regimes expand to isomorphic child sets. |
| [Node](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L355) | class | See signature and implementation. |
| [Edge](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L367) | class | See signature and implementation. |
| [Tree](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L384) | class | See signature and implementation. |
| [build_tree](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py#L451) | function | Breadth-first expansion of the branch tree from the Challenge 3 situation, quotiented by the implemented isomorphism relation (isomorphic regimes at any depth merge into one node).  Round 1 responds to the externally imposed Challenge 3 requirement; later rounds respond to the autonomous generator.  With ''supply'' False the generator's supply move is disabled (termination variant). |

## export

[code/derivation/export.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py)

> Machine-readable export of histories, regimes, trees, and claims.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [event_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L44) | function | See signature and implementation. |
| [event_from_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L58) | function | See signature and implementation. |
| [regime_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L78) | function | See signature and implementation. |
| [regime_sha256](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L88) | function | See signature and implementation. |
| [delta_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L94) | function | See signature and implementation. |
| [edge_events](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L98) | function | The event delta an edge applies to its parent.  Uniform for creation and merge edges (for creation edges it equals the recorded history difference; asserted by ''verify_full_export''). |
| [node_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L113) | function | See signature and implementation. |
| [edge_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L124) | function | See signature and implementation. |
| [tree_full_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L165) | function | Normalized DAG export: root history + per-node hashes + per-edge event deltas.  No per-node histories (deduplicated). |
| [tree_summary_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L176) | function | Committed summary: statistics plus the hash pinning the full export. |
| [verify_full_export](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L184) | function | Independent certification of a normalized DAG export.  Every node's history reconstructs along its creation edge and its regime hash is checked; then __every edge__ is certified: the parent history extended by the edge events is replayed, and  *a creation edge must reproduce the stored child exactly (hash   equality);* a merge edge must carry explicit datum/form bijections that map the   replayed result exactly onto the stored child representative's   structure (tokens excluded). |
| [dumps_deterministic](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L277) | function | See signature and implementation. |
| [write_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L283) | function | See signature and implementation. |
| [write_json_gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L288) | function | Write a reproducibly compressed JSON export (fixed mtime and compression level); returns the SHA-256 of the uncompressed bytes. |
| [read_json_gz](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py#L297) | function | See signature and implementation. |

## g1_class_receipt

[code/derivation/g1_class_receipt.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/g1_class_receipt.py)

> Deterministic receipt for the local finite-alphabet G1 result.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [sha256_bytes](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/g1_class_receipt.py#L109) | function | See signature and implementation. |
| [require_sha256](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/g1_class_receipt.py#L113) | function | See signature and implementation. |
| [quote_between](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/g1_class_receipt.py#L123) | function | See signature and implementation. |
| [quote_theorem_statement](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/g1_class_receipt.py#L133) | function | See signature and implementation. |
| [parse_axiom_reports](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/g1_class_receipt.py#L144) | function | See signature and implementation. |
| [build_receipt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/g1_class_receipt.py#L240) | function | See signature and implementation. |

## generator

[code/derivation/generator.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py)

> F5 run: reflective growth composed with pair-separation closure.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [chain_tags](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L55) | function | See signature and implementation. |
| [chain_rel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L59) | function | See signature and implementation. |
| [profile1](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L63) | function | See signature and implementation. |
| [profile2](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L73) | function | See signature and implementation. |
| [view](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L82) | function | What the declared observation regime sees of element ''i''.  ''automark_presence'' adds a presence bit that every receipt carries — indistinguishable from the tag bit already in the profile; ''automark_valued'' exposes the mark *value* (the index: presentation identity made observable); ''per_pair_fresh_mark'' exposes the set of repair observables applied to ''i''. |
| [obstructions](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L104) | function | The closure policy's demand: all unordered pairs of distinct carrier elements the regime cannot separate. |
| [RoundRecord](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L119) | class | See signature and implementation. |
| [BranchReport](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L141) | class | See signature and implementation. |
| [repair_per_pair](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L189) | function | Deterministic per-pair repair: while an obstruction exists, mint a fresh observable and apply it to the larger element of the lexicographically first unseparated pair.  Returns (repairs done, next fresh mark id).  Every repair is an external act. |
| [run_branch](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L207) | function | One branch: per round, one reflective growth step (internally enabled — never counted as an import), then the closure demand, then the strategy's repair. |
| [exclusion_check](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L236) | function | The F5 decision within bounds: does any declared strategy realize the endogenous cycle (fires, repairs, never imports)? |
| [middle_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L256) | function | The interior pairs — by the Lean exactness theorem, exactly the depth-1 obstructions of the bare chain. |
| [lean_agreement](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/generator.py#L266) | function | Cross-checks against the Lean theorems, decided by computation: obstruction exactness at depth 1; depth-2 near-end separation at n=4 and deep-interior collapse at n=5; valued marks separating every pair. |

## graph_genesis

[code/derivation/graph_genesis.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py)

> Deterministic mirror of ``lean4/Derivation/GraphGenesis.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [kind](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L97) | function | See signature and implementation. |
| [int_arg](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L101) | function | See signature and implementation. |
| [col_arg](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L105) | function | See signature and implementation. |
| [is_internal](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L109) | function | True exactly on the internal fragment (Lean ''IsInternal''). |
| [is_funding](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L114) | function | See signature and implementation. |
| [is_response_event](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L118) | function | The internal fragment plus the funding event the represented family prefixes to a created column (Lean ''IsResponseEvent''). |
| [arg_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L124) | function | See signature and implementation. |
| [event_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L130) | function | See signature and implementation. |
| [block_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L134) | function | See signature and implementation. |
| [blind_pair](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L141) | function | The Part-3 witness state (Lean ''blindPair''): two occurrences, one asserted, retained and protected difference, an observation declared but empty — all four obstruction conditions hold at the pair ''(0, 1)''. |
| [refinable](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L151) | function | A state whose same-level repair family is nonempty: refining the declared column by position 2 separates the obstructed pair and breaks no protected separation. |
| [supply_stages](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L161) | function | A state at which two supply events are live: the pair ''(0, 1)'' is asserted but not retained, and the pair ''(1, 2)'' is retained but not protected.  It witnesses that the graph stores DO move — under supply events, and only there. |
| [sample_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L171) | function | The declared sample pre-states.  One pre-observational, one observed-and-blind, one observed-and-separating, one refinable, one mid-supply, one terminal, one supplied tree, and genesis. |
| [declared_columns](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L193) | function | The declared column universe of the battery: the empty column, every singleton and every ascending pair over the carrier, plus every column already declared in the state. |
| [event_battery](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L205) | function | Every event kind at every argument within the declared bound: positions and tokens up to ''probe'' past the carrier, and every column of the declared column universe. |
| [changed_fields](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L227) | function | See signature and implementation. |
| [graph_stores_fixed](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L232) | function | Lean ''GraphStoresFixed'': the four graph stores agree. |
| [field_invariance_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L237) | function | The exhaustive battery: which fields each event kind moves. |
| [internal_alphabet](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L288) | function | See signature and implementation. |
| [internal_fragment_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L292) | function | Every internal trace up to the declared length, on every declared sample state: the four graph stores never move. |
| [mentions_only_existing](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L318) | function | Lean ''MentionsOnlyExisting'': the point a refinement adds and every point of a created column is already represented. |
| [block_shape](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L328) | function | Lean ''nextFamilyP_block_shape'': a single same-level repair, or a funding event followed by one created column.  There is no third shape. |
| [family_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L340) | function | The represented next-event family at every sample state: its block shapes, its range over the existing carrier, and its graph-store invariance. |
| [ProposalRecord](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L377) | class | A represented growth proposal (Lean ''ProposalRecord'').  Fields, and nothing else: one named block (proved to be a member of the complete Up family, but not canonical or unique), the old-position embedding and its retraction, the new pair with its provenance (parent position, fresh position), and the declared cost.  There is no license field, no execution field, and no activation field: the record is a PROPOSAL and carries no authority to execute. |
| [record_field_names](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L398) | function | See signature and implementation. |
| [carries_no_authority](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L402) | function | No field of the record names a license, an execution, an activation, a budget, or a gate. |
| [up_proposal](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L410) | function | The parent-indexed proposal at a represented position, with the identity embedding: the declared one-edge grammar keeps every old position where it was.  Cost is the declared block length. |
| [separated_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L422) | function | Every ordered pair of represented positions the declared observation separates (empty when nothing is declared). |
| [proposal_obligations](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L439) | function | Every obligation of the record, as a computable check. |
| [proposal_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L474) | function | Proposal obligations at every declared sample state with a represented parent, plus the no-authority checks. |
| [transport_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L504) | function | The proposal family transports under the renaming action, checked over the FULL permutation group on the declared carrier. |
| [tie_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L539) | function | Two equal-cost proposals whose executions are non-isomorphic: the family retains both and certifies neither as canonical. |
| [in_carrier_resolution](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L570) | function | The general in-carrier resolution (Lean ''obstruction_resolved_in_carrier''): under the Lean theorem's hypotheses — obstructed, distinct, represented, protected, licensed, live — the funded column block on the first endpoint is in the complete family, removes the obstruction, and changes no graph store. |
| [part3_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/graph_genesis.py#L598) | function | Witness that growth is not entailed by ''nextFamilyP''. |

## higher_structure

[code/derivation/higher_structure.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py)

> Deterministic mirror of ``lean4/Derivation/HigherStructure.lean``:
> the declared cell calculus, the four-occurrence demonstration
> complex, and the named invariants.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [Complex](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L24) | class | See signature and implementation. |
| [shell1](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L34) | function | See signature and implementation. |
| [shell2](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L39) | function | See signature and implementation. |
| [shell3](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L44) | function | See signature and implementation. |
| [cstep](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L50) | function | See signature and implementation. |
| [creplay](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L81) | function | See signature and implementation. |
| [k4_events](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L87) | function | See signature and implementation. |
| [k4](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L95) | function | See signature and implementation. |
| [k4_boundary](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L99) | function | See signature and implementation. |
| [alt_num](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L103) | function | The occurrence alternation number. |
| [subsets_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L108) | function | See signature and implementation. |
| [cut_census](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L115) | function | The cut census: faithful two-block observations of an ''n''-carrier separating the designated pair. |
| [bd1](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L126) | function | See signature and implementation. |
| [bd2](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L130) | function | See signature and implementation. |
| [bd2_neg](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L134) | function | The opposite orientation convention (non-forcing witness). |
| [bd3](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L140) | function | See signature and implementation. |
| [push1](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L145) | function | See signature and implementation. |
| [push2](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L149) | function | See signature and implementation. |
| [coeff_v](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L153) | function | See signature and implementation. |
| [coeff_e](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L157) | function | See signature and implementation. |
| [d2_zero_triangles](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L161) | function | See signature and implementation. |
| [d2_zero_tet](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L166) | function | See signature and implementation. |
| [boundary_not_forced](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/higher_structure.py#L170) | function | Two distinct boundary conventions, both with vanishing composite: the convention is declared, not derived. |

## interpreter_boundary

[code/derivation/interpreter_boundary.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py)

> Stage VIII mirror: the interpreter boundary (I0-I5).

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [Desc](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L56) | class | A constitution description: six independent toggles, one per load-bearing guard of the sealed kernel.  Inert data (quotation); only ''interp_step'' gives it a semantics (interpretation). |
| [all_descs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L82) | function | The complete 64-member family, in the Lean enumeration order of ''Constitution.allDescs'' (first field slowest, last fastest, ''False'' before ''True''). |
| [interp_step](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L92) | function | Exact mirror of ''Constitution.interpStep'': one small-step machine consuming a description and an event.  With every toggle on it is the sealed kernel (mirror of ''interp_describe''). |
| [behavior_vector](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L211) | function | The evaluated code's outcomes on the declared basis. |
| [distinct_on_basis](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L218) | function | The number of pairwise behaviorally distinct evaluated codes on the declared basis (64 = the whole family is separated). |
| [self_description_on_basis](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L226) | function | Mirror of ''Constitution.interp_describe'' on the declared basis: the kernel's code, executed by the family evaluator, is the sealed step. |
| [index_world](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L243) | function | The world whose carrier length encodes the index ''i''. |
| [diag](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L248) | function | The diagonal interpreter against the code list ''cs'': at a world whose carrier length indexes into ''cs'', run the code at that index and extend the transition-inert notes by one element; elsewhere, do nothing (mirror of ''InterpreterBoundary.diag''). |
| [diagonal_misses_all](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L264) | function | Exhaustive check that ''f'' differs from every coded interpreter at its indexed world (the tower_persists witness property).  A fake diagonal that copies a member fails at that member's index. |
| [eval_opt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L283) | function | Mirror of ''InterpreterBoundary.evalOpt'': coded members evaluate as before; the uncoded top ''None'' REFUSES — a typed verdict in the codomain, never a hidden failure. |
| [carrier](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L299) | function | The 65-occurrence carrier: the 64 codes plus the uncoded interpreter role (''None''). |
| [boundary_rel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L305) | function | The asserted difference (= retention store = protected-demand store): exactly the pair (kernel description, interpreter role). |
| [irrefl](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L311) | function | Exhaustive irreflexivity over a finite carrier. |
| [candidate_a](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L319) | function | Candidate A on the boundary setting: the witnessed pair is asserted and the relation is irreflexive (exhaustive over the 65 occurrences). |
| [candidate_f](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L328) | function | Candidate F: A plus retention plus protection on the witnessed pair.  Retention and protection are DECLARED (the stores are the same relation data), priced as declarations. |
| [collapse_obstructed](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L339) | function | Mirror of ''i5_collapse_obstructed'': if ''q'' identifies the endpoints, the pushforward relation carries a self-pair, so its irreflexivity is lost (obstruction relative to the protected law). |
| [event_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L359) | function | See signature and implementation. |
| [world_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L374) | function | See signature and implementation. |
| [basis_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L386) | function | See signature and implementation. |
| [boundary_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L413) | function | See signature and implementation. |
| [interpreter_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/interpreter_boundary.py#L424) | function | The full artifact payload.  ''partial_top'' records the typed verdict of the uncoded top; absolute no-outside is NOT claimed anywhere in this payload. |

## iso

[code/derivation/iso.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py)

> Implemented isomorphism relation and canonical forms.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [IsoBudgetError](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L37) | class | The declared permutation budget was exceeded. |
| [serialize](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L123) | function | Total serialization of the regime under the bijection pair. |
| [canonical_witness](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L144) | function | Canonical key together with a bijection pair attaining it. |
| [canonical](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L162) | function | Canonical key under the implemented isomorphism relation. |
| [find_iso](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L174) | function | A bijection pair ''(dmap, fmap)'' with ''serialize(a, dmap, fmap) == serialize(b, identity)'' — i.e. an isomorphism carrying ''a'' exactly onto ''b'''s structure (tokens excluded) — or ''None'' when the regimes are not isomorphic.  The returned pair is re-verified before being returned. |
| [canonical_bruteforce](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L198) | function | Reference canonical key: minimum over *all* bijection pairs, with no refinement.  Test use only (factorial blowup).  The serialization carries the arity table with the bijection, so equal reference keys characterize isomorphism.  Note the refined ''canonical'' minimizes over a subset of bijections; the two keys may differ as values, but equality of keys agrees between the two functions (the refinement is isomorphism-invariant), which is what the tests check. |
| [isomorphic](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L215) | function | See signature and implementation. |
| [rename](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L219) | function | Apply a bijection pair to produce an isomorphic regime (test helper and invariance witness). |
| [group_by_canonical](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L238) | function | Group payloads by the canonical key of their regime, preserving insertion order inside each class. |
| [automorphisms](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L265) | function | All automorphisms of the regime: bijection pairs under which the renamed regime equals the regime itself (tokens ignored). |
| [pair_orbits](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/iso.py#L288) | function | Orbits of unordered data pairs under the automorphism group of the regime, each orbit sorted, orbits ordered by their least member.  The orbit decomposition is isomorphism-equivariant: renaming the regime by any bijection maps orbits onto orbits.  Selecting one representative per orbit therefore yields an equivariant challenge policy (unlike raw least-pair selection, which depends on the representative labeling). |

## local_strategy

[code/derivation/local_strategy.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py)

> Executable mirror of the local finite-alphabet G1 class.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [ImportDiscipline](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L27) | class | See signature and implementation. |
| [ball](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L32) | function | Lean's fixed-length natural-number ball ''i - d + k''. |
| [encode](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L40) | function | The little-endian positional encoding from ''CapacityBound''. |
| [profile_code](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L52) | function | See signature and implementation. |
| [LocalStrategy](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L57) | class | See signature and implementation. |
| [base_obstructions](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L133) | function | See signature and implementation. |
| [fires_within](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L144) | function | Whether the inherited pre-repair view fires in the stated bound. |
| [clears_within](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L152) | function | Bounded mirror of ''Clears''; never promoted to the general proof. |
| [identity_grade_within](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L163) | function | See signature and implementation. |
| [finite_declaration_within](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L174) | function | Check the declared bound on carrier points through ''max_chain''. |
| [finite_factor_table](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L189) | function | Find a bounded factor table, or reject a fiber-inconsistent view.  This is the executable negative test for the unconstrained-view trap. It is a finite check only; class members instead carry the factor by construction. |
| [capacity_threshold](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L215) | function | See signature and implementation. |
| [capacity_collision](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L223) | function | Concrete collision at the theorem's exact threshold, when finite. |
| [classification](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L237) | function | See signature and implementation. |
| [artifact_payload](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/local_strategy.py#L249) | function | See signature and implementation. |

## model

[code/derivation/model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py)

> Admitted regimes, admission events, and replay.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [AdmissionError](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L27) | class | An event is ill-formed relative to the current regime. |
| [Regime](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L32) | class | Admitted state.  ''data'':  admitted data in admission order (entries are presentation            tokens; internal identity is the index). ''forms'': admitted judgment forms; entry ''a'' at index ''f'' means form            ''f'' has arity ''a >= 1''. ''insts'': admitted judgment instances ''(form, args)''. ''rules'': forms carrying the uniform all-tuples rule (every well-formed            instance of the form counts as derivable). ''reqs'':  externally imposed persistent separation requirements            ''(i, j)'' with ''i < j''. |
| [Supply](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L60) | class | External presentation of a token.  Not an admission. |
| [AdmitDatum](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L67) | class | Admission of a presented token as a datum.  Re-admission of an already admitted token is a designation of the existing datum, not a duplication (declared metatheoretic convention: presentation identity dedups admissions). |
| [AdmitForm](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L79) | class | See signature and implementation. |
| [AdmitInst](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L84) | class | See signature and implementation. |
| [AdmitRuleAll](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L90) | class | See signature and implementation. |
| [Impose](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L95) | class | External requirement: data ''i'' and ''j'' must be internally separable.  Requirements are persistent constraints. |
| [step](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L106) | function | Apply one event.  Deterministic; raises ''AdmissionError'' on ill-formed admissions. |
| [replay](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L142) | function | Replay a history from ''base'' (genesis by default).  This is the replay rule: every certified regime must equal the replay of its recorded history. |
| [certify](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py#L153) | function | Check a claimed regime against its recorded history. |

## observe

[code/derivation/observe.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py)

> Internal observation: contexts, profiles, observational equivalence.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [slot_tuples](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L30) | function | All slot tuples of the given arity over ''n_data'' data, in a fixed deterministic order (hole first, then data by index). |
| [contexts](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L37) | function | All contexts of the regime, deterministically ordered. |
| [plug](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L47) | function | See signature and implementation. |
| [derivable](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L52) | function | See signature and implementation. |
| [profile](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L56) | function | See signature and implementation. |
| [profiles](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L60) | function | See signature and implementation. |
| [separable](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L68) | function | See signature and implementation. |
| [witness](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L72) | function | First context (deterministic order) distinguishing ''i'' from ''j'', or ''None'' if the pair is collapsed. |
| [collapsed_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L81) | function | All pairs ''i < j'' with equal profiles, lexicographically ordered.  These are exactly the unresolved separation demands of the regime: an accepted regime satisfies all imposed requirements, so no collapsed pair is already required. |
| [satisfies](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observe.py#L97) | function | All imposed separation requirements hold. |

## observer_inventory

[code/derivation/observer_inventory.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py)

> Nine-slot inventory of existing primitive-difference objects.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [local_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L69) | function | See signature and implementation. |
| [irrefl_census_on_two](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L78) | function | See signature and implementation. |
| [witnesses_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L88) | function | See signature and implementation. |
| [reversal_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L101) | function | See signature and implementation. |
| [defect_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L116) | function | See signature and implementation. |
| [edge_count](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L130) | function | Off-diagonal occupancy: how many off-diagonal pairs are present.  Matches the Lean ''edgeCount'', which reads only the two off-diagonal slots of the two-element carrier; diagonal (self-loop) pairs are never counted, so the value agrees with ''len(rel)'' exactly on irreflexive relations. |
| [is_sym_bit](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L140) | function | Both-orientations bit on the two-element carrier's off-diagonal slots.  Matches the Lean ''isSymBit''; diagonal pairs are never read. |
| [residuals_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L147) | function | See signature and implementation. |
| [inventory_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L159) | function | See signature and implementation. |
| [as_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/observer_inventory.py#L194) | function | See signature and implementation. |

## primdiff

[code/derivation/primdiff.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py)

> Primitive difference: finite searches and countermodels.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [Pointed](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L31) | class | See signature and implementation. |
| [enumerate_pointed](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L46) | function | All pointed structures on the carrier ''range(n)'', deterministic order. |
| [a1](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L57) | function | See signature and implementation. |
| [irreflexive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L61) | function | See signature and implementation. |
| [a1i](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L65) | function | See signature and implementation. |
| [a3](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L69) | function | See signature and implementation. |
| [all_functions](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L73) | function | See signature and implementation. |
| [compose](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L77) | function | See signature and implementation. |
| [closure](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L81) | function | Closure of an endofunction family under identity and composition (a finite monoid; computed to fixpoint). |
| [a4](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L98) | function | See signature and implementation. |
| [merge_map](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L102) | function | The map identifying ''y'' with ''x'' and fixing everything else. |
| [candidate_predicates](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L112) | function | The candidate readings evaluated on one pointed structure.  A4 is sampled at the declared family choices. |
| [implication_matrix](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L129) | function | Exhaustively test every implication P -> Q between candidate readings over all pointed structures with carrier size <= ''max_n''; record a countermodel for every failure. |
| [pointed_maps](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L185) | function | All functions between the carriers preserving the designated points. |
| [all_functions_between](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L195) | function | See signature and implementation. |
| [preserves_rel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L199) | function | See signature and implementation. |
| [two_element_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L213) | function | Initiality of the oriented two-element structure among pointed witnessed structures, minimal carriers per axiom set, and non-forcedness evidence, all by brute force. |
| [automorphisms](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L265) | function | See signature and implementation. |
| [invariant_separating_classifiers](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L276) | function | Two-valued classifiers separating the designated pair and constant on every (unpointed) automorphism orbit: the definable observers. |
| [observer_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L291) | function | See signature and implementation. |
| [pushforward](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L319) | function | See signature and implementation. |
| [collision](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L323) | function | See signature and implementation. |
| [transpose](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L327) | function | See signature and implementation. |
| [symmetrize](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L331) | function | See signature and implementation. |
| [irreflexive_relations_on](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L335) | function | Every irreflexive relation on ''range(n)'', deterministic order. |
| [transposition_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L344) | function | Carrier-2 facts about ''CARRIER_SWAP'': it carries each orientation onto the other, squares to the identity, is an automorphism of the symmetrization and not of either orientation, and the unpointed inhabited irreflexive relations are exactly those three. |
| [collapse_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L376) | function | Exhaustive verification over the declared scope:  *pushforward irreflexivity fails exactly on collisions;* collision is invariant under transposition (orientation-blind); * identifying a witnessed pair always collides (an obstruction relative to the   irreflexivity commitment) while the pushforward always exists as a   bare structure (no obstruction without it). |
| [min_carrier_for_k](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L415) | function | Smallest carrier hosting k distinct irreflexive asserted pairs. |
| [carrier_table](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L424) | function | See signature and implementation. |
| [collision_profile](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L435) | function | Which merges collide: the collapse-level shadow of the structure. |
| [pointed_isomorphic](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L445) | function | Pointed isomorphism: some carrier bijection transports the designated points onto the designated points and the relation onto the relation.  The bijection may move the raw point indices. |
| [frontier_profile_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primdiff.py#L460) | function | Obstruction profiles do not classify pointed structures: the oriented edge and its reverse share a profile yet are not pointed-isomorphic. |

## primitive_core

[code/derivation/primitive_core.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py)

> Primitive-difference candidate space: exhaustive finite enumeration.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [Setting](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L86) | class | One point of the declared finite universe. |
| [identity_table](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L109) | function | See signature and implementation. |
| [const0_table](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L113) | function | See signature and implementation. |
| [ops_family](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L117) | function | See signature and implementation. |
| [decoration_rel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L127) | function | See signature and implementation. |
| [enumerate_base](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L135) | function | All ''(r, a, b)'' on the carrier ''range(n)'': relations by bit mask over the row-major pair list, then designated points, ascending -- a fixed deterministic order. |
| [enumerate_settings](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L147) | function | The declared finite universe in a fixed deterministic order: carriers ascending, base data as in ''enumerate_base'', then the declared decoration lists in declared order.  At ''n = 1'' the identity and const_0 tables coincide extensionally; enumeration items are not deduplicated (recorded in ''bounds''). |
| [irreflexive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L174) | function | See signature and implementation. |
| [symmetric](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L178) | function | See signature and implementation. |
| [cotransitive](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L182) | function | Every asserted pair splits every point: for all ''(x, y)'' in ''r'' and all ''z'', ''(x, z)'' in ''r'' or ''(z, y)'' in ''r''. |
| [compose](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L190) | function | See signature and implementation. |
| [closure](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L194) | function | Closure of an endofunction family under identity and composition: actual function tables, iterated to fixpoint. |
| [closure_cached](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L213) | function | See signature and implementation. |
| [evaluate](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L220) | function | All nine candidate readings on one setting.  ''Bl'' is encoded as ''A'': locatedness is automatic on decidable finite relations (see ''BL_NOTE''). |
| [witness_key](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L259) | function | The declared minimality key ''(n, len(r), len(ret)+len(prot), len(ops), sorted(r), a, b)''; ties broken deterministically by ''(sorted(ret), sorted(prot), sorted(ops))''. |
| [cell_names](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L277) | function | See signature and implementation. |
| [ScanResult](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L282) | class | One pass over the declared universe: per-candidate extents, the key-minimal countermodel per ordered cell (or ''None''), and the sub-bound cotransitivity check for the ''A->Bc'' cell. |
| [scan_settings](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L293) | function | See signature and implementation. |
| [lean_tag](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L425) | function | See signature and implementation. |
| [matrix_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L434) | function | Cross-check the computed matrix against the expected table and build the artifact payload; any mismatch raises ''ValueError''.  Per cell, ''status'' is the resolved status (IMPLIES cells carry a Lean implication proof; OPEN_LOCATED cells are the declared Prop-level locatedness gaps) and ''search'' is the raw finite search outcome (COUNTERMODEL / NO_COUNTERMODEL_IN_BOUNDS). |
| [two_element_classification](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L515) | function | All relations on the two-element carrier with ''a = 0, b = 1'' that satisfy ''A'', compared up to relation equality: exactly the oriented edge and the symmetric pair survive (Lean: ''bool_irrefl_witness_classification'').  Raises on any deviation from ''expected_survivors''. |
| [surjections](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L561) | function | See signature and implementation. |
| [kernel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L565) | function | See signature and implementation. |
| [partition_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L572) | function | See signature and implementation. |
| [presentation_branching](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L579) | function | Presentation branching, finite mirror: source carrier 3 with the designated edge ''(0, 1)''; presentations are surjections onto ''range(m)'' with ''m <= 3'', faithful when ''q(0) != q(1)''.  Coarseness direction (documented): ''q1 <= q2'' iff ''ker(q1)'' is a SUBSET of ''ker(q2)''.  A larger kernel identifies more, so ''q2'' is the coarser presentation and the maximal elements are the coarsest faithful presentations.  Of the three two-block partitions of the carrier, ''{0,1}\|{2}'' merges the designated edge and is unfaithful, so the faithful maximal-coarse kernel classes number exactly two; th |
| [bounds_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L675) | function | See signature and implementation. |
| [candidates_payload](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_core.py#L696) | function | See signature and implementation. |

## primitive_passage

[code/derivation/primitive_passage.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py)

> Deterministic mirror of ``lean4/Derivation/PrimitivePassage.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [PS](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L26) | class | The passage state (Lean ''PState''). |
| [sep_col](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L43) | function | See signature and implementation. |
| [sep_p](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L47) | function | See signature and implementation. |
| [zero_p](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L51) | function | See signature and implementation. |
| [obst_p](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L55) | function | Active obstruction: retained, protected, observation DECLARED, observer-zero — the four-condition conjunction. |
| [wf_pair](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L64) | function | See signature and implementation. |
| [refine_ok](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L72) | function | See signature and implementation. |
| [col_ok](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L85) | function | See signature and implementation. |
| [pstep](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L94) | function | The guarded step (Lean ''step''): dedup admission, wf guards, certificate-bearing refusal, budget/license gates on structure creation, absorbing terminal. |
| [preplay](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L164) | function | See signature and implementation. |
| [response_menu](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L170) | function | See signature and implementation. |
| [repair_family_p](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L176) | function | See signature and implementation. |
| [extension_proposals](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L185) | function | See signature and implementation. |
| [obstructed_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L190) | function | See signature and implementation. |
| [next_family_p](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L194) | function | The represented next-event family (Lean ''nextFamilyP''): repair blocks then funded extension blocks, per obstructed protected pair. |
| [grow_block](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L211) | function | See signature and implementation. |
| [grow_hist](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L223) | function | See signature and implementation. |
| [graph_at](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L230) | function | See signature and implementation. |
| [path_state](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L234) | function | The characterized record (Lean ''pathState''): the grown state at stage ''k + 1''. |
| [k4_passage_hist](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L245) | function | The passage history of the complete four-occurrence graph. |
| [growth_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L259) | function | The growth of the first graph, checked round by round against the characterized record, with per-round obstruction, response, resolution, and creation records. |
| [arrow_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/primitive_passage.py#L297) | function | Status of every passage arrow, with executable witnesses. |

## refusal

[code/derivation/refusal.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py)

> Refusal as a difference source: discipline comparison.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [Sup](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L24) | class | See signature and implementation. |
| [Adm](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L29) | class | See signature and implementation. |
| [Form](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L34) | class | See signature and implementation. |
| [Inst](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L39) | class | See signature and implementation. |
| [RSt](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L47) | class | See signature and implementation. |
| [readmit_silent](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L76) | function | See signature and implementation. |
| [readmit_meta](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L80) | function | See signature and implementation. |
| [readmit_fact](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L86) | function | See signature and implementation. |
| [readmit_reify_untagged](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L90) | function | See signature and implementation. |
| [readmit_reify_tagged](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L94) | function | See signature and implementation. |
| [step](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L107) | function | See signature and implementation. |
| [observable_profile](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L125) | function | Object-level observables of datum ''i'': the unary instance and, where declared, the tag. |
| [separable](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L131) | function | See signature and implementation. |
| [swap_two](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L135) | function | Index swap on a two-datum state (tokens travel with indices). |
| [alphabet](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L148) | function | See signature and implementation. |
| [reachable](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L159) | function | See signature and implementation. |
| [discipline_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L191) | function | See signature and implementation. |
| [equivalence_check](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L245) | function | reify_untagged and occurrence admission reach exactly the same states from one token (theorem 'reifyUntagged_eq_occurrence', checked exhaustively here). |
| [orientation_check](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L259) | function | The tagged discipline's two-occurrence state is not swap-invariant (canonical orientation); the untagged one is (per-act choice required). |
| [capability_prices](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal.py#L284) | function | Imported capabilities per discipline (the declared bill). |

## refusal_frontier

[code/derivation/refusal_frontier.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py)

> Frontier Run 006: bounded search over refusal/reflection protocols.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [Proto](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L41) | class | See signature and implementation. |
| [enumerate_protocols](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L90) | function | See signature and implementation. |
| [FState](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L107) | class | See signature and implementation. |
| [step_f](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L152) | function | See signature and implementation. |
| [events_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L168) | function | See signature and implementation. |
| [reachable_f](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L181) | function | See signature and implementation. |
| [notions](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L208) | function | The declared notions of two-ness, kept separate (n4, two histories, is a protocol-level metatheoretic notion computed in the report). |
| [swap_first_two](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L244) | function | Index swap of positions 0 and 1 (only meaningful when the carrier has exactly two elements). |
| [oriented_two](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L258) | function | See signature and implementation. |
| [protocol_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L270) | function | See signature and implementation. |
| [cost_a](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L325) | function | Cost order A: total declared imports. |
| [cost_b](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L330) | function | Cost order B: lexicographic (external token acts; sorts and constructors; rules and symbols). |
| [minimum_table](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L344) | function | See signature and implementation. |
| [normal_form_check](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L372) | function | T10: target-relative provenance dependencies, each checked exhaustively over the declared class — one check per claim made in the paper:  *every ''witnessed_irreflexive'' reacher makes at least one   declared purchase;* every ''witnessed_relation'' reacher has the relation rule; *every one-token ''two_carrier'' reacher has occurrence or datum   retention;* every ''separable_pair'' reacher and every ''oriented_pair''   reacher has a tag or a relation rule (the carrier-profile   channels); * every ''two_result_constructors'' reacher has the binary result   algebra (the result-outcome channel |
| [notion_matrix](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/refusal_frontier.py#L446) | function | Implications among the nine *state-level* notions of two-ness, evaluated over every reachable state of every protocol; countermodels recorded per refuted implication.  The remaining declared notions are not state predicates and are reported separately: two histories and two states are metatheoretic (''histories_collapse''); two event classes is protocol-level (the report flag); orientation is a per-state refinement of separability (''oriented_two''). |

## renaming_structure

[code/derivation/renaming_structure.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py)

> Deterministic mirror of ``lean4/Derivation/RenamingStructure.lean``
> (Goal 1): the renaming structure around ``Up``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [id_ren](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L42) | function | The identity renaming at scale ''n''. |
| [inv_ren](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L47) | function | The inverse renaming. |
| [comp_ren](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L55) | function | Composition: apply ''tau'' first, then ''sigma''. |
| [group_laws](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L60) | function | The group laws, exhaustive over the whole symmetric group. |
| [sample_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L80) | function | Declared sample states on an ''n''-occurrence carrier. |
| [action_laws](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L85) | function | ''act_id'' unconditionally; ''act_comp'' and ''act_inv'' on the well-formed scope. |
| [transport_laws](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L108) | function | Block and family transport respect identity and composition. |
| [coherence](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L136) | function | Replay of an Up block commutes with a COMPOSED renaming, and the composite route agrees with the two-step route. |
| [orbit_no_selection](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L162) | function | Every named source block has its exact named orbit image. |
| [collapse_map](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L183) | function | An arbitrary NON-BIJECTIVE map: everything to the root. |
| [raw_rename_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L188) | function | Push a store forward along an arbitrary map (no inverse, so no carrier re-indexing is definable). |
| [non_bijective_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L197) | function | An arbitrary map admits no left inverse and its pushforward is not a legal store, so it does not instantiate this renaming action.  This is deliberately not a claim about all possible monoid actions by non-bijective maps. |
| [equal_size_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L220) | function | Equal carrier size (even with a literally equal family) is not relatedness: no renaming carries one state to the other. |
| [equal_cost_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L235) | function | Equal cost identifies nothing: two same-cost family members execute to non-isomorphic states. |
| [renaming_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/renaming_structure.py#L252) | function | See signature and implementation. |

## represented

[code/derivation/represented.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py)

> Exact finite mirror of the represented-progress kernel.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [World](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L37) | class | See signature and implementation. |
| [sep](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L61) | function | See signature and implementation. |
| [sat](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L65) | function | See signature and implementation. |
| [viol](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L69) | function | See signature and implementation. |
| [quiescent](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L73) | function | See signature and implementation. |
| [mark_apply](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L77) | function | See signature and implementation. |
| [preserves](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L84) | function | See signature and implementation. |
| [discharges_some](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L88) | function | See signature and implementation. |
| [mark_ok](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L92) | function | See signature and implementation. |
| [aug_apply](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L99) | function | See signature and implementation. |
| [increase](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L103) | function | See signature and implementation. |
| [aug_ok](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L112) | function | See signature and implementation. |
| [response_menu](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L120) | function | See signature and implementation. |
| [repairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L124) | function | See signature and implementation. |
| [repair_family](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L128) | function | The internally determined successor family: every accepted tied response, retained; no least representative is chosen anywhere. |
| [obstructed](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L134) | function | A recorded requirement plus the exhaustive failure of the declared finite response menu — never mere lookalikeness. |
| [req_ok](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L142) | function | See signature and implementation. |
| [step](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L153) | function | See signature and implementation. |
| [replay](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L203) | function | See signature and implementation. |
| [wf](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L209) | function | See signature and implementation. |
| [progress_story](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L228) | function | See signature and implementation. |
| [block_events](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L254) | function | See signature and implementation. |
| [hist_up_to](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L261) | function | See signature and implementation. |
| [events_all_accepted](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L268) | function | Every event on the supplied stream changes the state: nothing is silently rejected. |
| [productivity_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L280) | function | See signature and implementation. |
| [wit_valid](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L319) | function | See signature and implementation. |
| [koenig_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L323) | function | See signature and implementation. |
| [verdict](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L343) | function | See signature and implementation. |
| [cert_pos](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L347) | function | See signature and implementation. |
| [cert_neg](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L351) | function | See signature and implementation. |
| [certification_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L355) | function | See signature and implementation. |
| [step_sched](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L389) | function | See signature and implementation. |
| [step_gensym](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L395) | function | See signature and implementation. |
| [step_oracle](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L401) | function | See signature and implementation. |
| [obstructed_trunc](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L411) | function | See signature and implementation. |
| [overwrite_first](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L417) | function | See signature and implementation. |
| [step_head](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L421) | function | See signature and implementation. |
| [countermodel_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L433) | function | See signature and implementation. |
| [mutation_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/represented.py#L491) | function | See signature and implementation. |

## stable_content

[code/derivation/stable_content.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py)

> Deterministic mirror of ``lean4/Derivation/StableContent.lean``
> (audit repair).

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [prot_sep](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L39) | function | Protected separation: protected AND separated by the declared observation.  A property of the state — not yet a stability claim. |
| [quiescent_p](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L48) | function | No pair below ''n'' is actively obstructed. |
| [event_battery](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L54) | function | A deterministic battery covering every event kind. |
| [sample_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L71) | function | Deterministic sample states: grown, declared, budgeted, in several observation stages. |
| [is_trace_excluded_event](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L87) | function | Event forms omitted by the restricted trace fragment.  This is a syntactic classification only.  It does not assert who owns or emits an event; generated blocks may themselves contain a ''setBudget'' event. |
| [persistence_check](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L97) | function | Every protected separation survives every battery event on every sample state (the SUFFICIENCY direction). |
| [replay_persistence_check](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L110) | function | Sufficiency along multi-event traces: every protected separation survives every battery trace up to the declared depth and breadth bound. |
| [halted_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L132) | function | Countermodel 1 to the converse: on an absorbed state every replay is inert, so an UNPROTECTED separation is trace stable. |
| [unfunded_countermodel](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L147) | function | Countermodel 2 to the converse: on a live but UNFUNDED state no event in the restricted fragment changes the observation, so an UNPROTECTED separation is restricted-stable.  This does not establish stability under the full grammar. |
| [unprotected_unstable](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L170) | function | Countermodel 3 (witness-borne instability): an accepted, funded refinement — discharging a protected obstruction, preserving every protected separation — destroys the separation of an unprotected pair. |
| [quiescence_check](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L188) | function | Quiescence coincides with every retained protected pair being protected-separated, on every declared sample state and every battery successor.  A statement about protected separation, NOT about trace stability. |
| [stable_content_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/stable_content.py#L208) | function | See signature and implementation. |

## trace_algebra

[code/derivation/trace_algebra.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py)

> Deterministic mirror of ``lean4/Derivation/TraceAlgebra.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [post_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L51) | function | Lean ''postOf'': the state an event installs once its guard is discharged. |
| [step_by_normal_form](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L87) | function | Lean ''step_eq_ite'': the step IS the guarded post-state. |
| [TRecord](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L97) | class | Lean ''TRecord'': pre-state, event, discharged guard, post-state, effect class, resource delta. |
| [make_record](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L110) | function | See signature and implementation. |
| [wf_record](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L117) | function | Lean ''WFRecord'': no field of a record is free data. |
| [aligned](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L128) | function | Lean ''Aligned''. |
| [end_state](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L138) | function | Lean ''endState''. |
| [erase_trace](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L143) | function | Lean ''eraseTrace''. |
| [legal_trace](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L148) | function | Lean ''LegalTrace''. |
| [build_trace](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L153) | function | The typed trace of the accepted prefix-steps of a history: raw attempts that the guards refuse are not records. |
| [comm_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L181) | function | The declared commutation battery: every state of the alphabet mirror's space with an empty refusal store, plus one halted state. |
| [obstructed_state](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L190) | function | See signature and implementation. |
| [funded_state](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L195) | function | See signature and implementation. |
| [refine_state](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L199) | function | See signature and implementation. |
| [one_occurrence_state](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L204) | function | See signature and implementation. |
| [named_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L208) | function | The declared small battery used for the rewrite-soundness spot check (soundness itself is proved universally in Lean). |
| [cons_nf](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L231) | function | Lean ''consNF''. |
| [nf](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L240) | function | Lean ''nf'': the computed normal form. |
| [no_redex](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L249) | function | Lean ''noRedex''. |
| [rw_reducts](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L256) | function | Every one-step reduct of ''l'' under the two rules, in the context closure (Lean ''Rw''). |
| [normal_forms](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L270) | function | Every irreducible list reachable from ''l''. |
| [list_battery](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L293) | function | Every event list of length at most ''max_len'' over the declared rewrite alphabet. |
| [identity_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L312) | function | Inertness, absorption and idempotence, checked exhaustively over the alphabet mirror's state space and event battery. |
| [trace_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L339) | function | Typed traces: a declared history from genesis, its typed record chain, and the erasure/replay agreement. |
| [commutation_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L375) | function | The full ordered commutation matrix over the declared battery, with the smallest witness for every non-commuting pair. |
| [frame_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L408) | function | The frame conditions: the declared insensitivity predicates are sound (the frame law holds for every insensitive event over the battery) and tight (it fails for every excluded event). |
| [internal_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L461) | function | What a trace of non-environment events cannot do, and the non-erasability of a refusal record. |
| [scoping_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L492) | function | Replay equivalence is scoped to a declared start class. |
| [rewrite_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/trace_algebra.py#L509) | function | The two-rule rewrite system: soundness at every battery state, termination, confluence with a unique normal form — and the incompleteness witness. |

## transition_alphabet

[code/derivation/transition_alphabet.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py)

> Deterministic mirror of ``lean4/Derivation/TransitionAlphabet.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [accepted](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L52) | function | Lean ''Accepted'': the transition moves the represented state. |
| [guard_holds](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L57) | function | Lean ''guardHolds'': the exact acceptance condition, constructor by constructor.  ''accepted_eq_guardHolds'' is the theorem that this agrees with :func:'accepted'; the mirror re-checks it. |
| [field_delta](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L96) | function | Lean ''fieldDelta'': which of the nine fields changed. |
| [obstructed_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L136) | function | Lean ''obstructedPairs''. |
| [gained_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L141) | function | See signature and implementation. |
| [lost_pairs](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L146) | function | See signature and implementation. |
| [obst_effect](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L151) | function | Lean ''obstEffect''.  The classifier is ORDERED: a step that both loses and gains obstructed pairs is reported as ''removed''.  No accepted step of the declared class exercises that order, and the artifact records the check (''mixed_obstruction_steps''). |
| [budget_delta](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L173) | function | Lean ''budgetDeltaOf''. |
| [continuity_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L182) | function | Lean ''continuityOf''. |
| [profile_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L192) | function | Lean ''profileOf'': the full seven-component effect profile. |
| [sig_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L201) | function | Lean ''sigOf'': the declared one-step profile projection. |
| [erase_guard](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L209) | function | Lean ''eraseGuard''. |
| [effect_sig_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L214) | function | See signature and implementation. |
| [wf_class](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L222) | function | Lean ''wfB'' / ''WFClass'': live, and protection contained in retention.  Both conditions are invariants of replay from genesis; the second is load-bearing (''retention_creates_outside_class''). |
| [prot_s](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L294) | function | Lean ''protS'': the post-state of an accepted protection. |
| [class_of](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L299) | function | Lean ''classOf''.  Protection and declaration split by what they do to the obstruction set; every other constructor contributes one class. |
| [enumerate_states](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L330) | function | The declared finite state space: two occurrence positions, the two off-diagonal pairs in every store, four declared observations, unit budget, both licenses, both refusal records. |
| [state_size](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L366) | function | The declared size measure (Lean ''sizeP''). |
| [state_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L373) | function | See signature and implementation. |
| [event_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L387) | function | See signature and implementation. |
| [sig_json](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L397) | function | See signature and implementation. |
| [partition_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L411) | function | Exhaustive check over the declared space: guard agreement, the partition (every accepted transition of a well-formed state has the signature of exactly one class), and the absence of mixed obstruction steps. |
| [codebook_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L461) | function | Sizes of the declared code image, with and without the guard.  These counts are relative to ''CLASS_SIGS'' and are not a quotient or a presentation-invariant cardinality. |
| [contextual_countermodel_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L486) | function | Concrete failures of right congruence for the one-step code.  A common suffix separates two equal signatures.  Therefore code equality cannot replace raw events in a compositional trace. |
| [witness_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L523) | function | Exhaustive minimum witnesses: for every class, the smallest state of the declared space (by :func:'state_size', ties broken by enumeration order) that accepts a battery event into that class. |
| [invariance_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L552) | function | The two profile components that are NOT invariants of the transition, with their witnesses, and the two facts that survive. |
| [ownership_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/transition_alphabet.py#L593) | function | Declared constructor policy classes checked against the actual internal generator ''nextFamilyP'' over the declared space.  The classification "no externally classified constructor is ever generated internally" is REFUTED: every extension block begins with a unit budget write.  The labels are not issuer provenance. |

## weight_profile

[code/derivation/weight_profile.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py)

> Deterministic mirror of ``lean4/Derivation/WeightProfile.lean``.

| Public definition | Kind | Source documentation |
| --- | --- | --- |
| [carrier_list](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L19) | function | Carrier-facing reports require each label exactly once. |
| [total](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L24) | function | Raw list total; repeated labels count with multiplicity. |
| [same_profile](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L29) | function | Same normalized profile, cross-multiplied - no division. |
| [scale](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L36) | function | See signature and implementation. |
| [same_ray](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L40) | function | Exists a positive pair (a, b) below the bound with a*w == b*v pointwise. |
| [all_weights](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L49) | function | See signature and implementation. |
| [profile_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L55) | function | Equivalence, ray classification, support, order, and the forgotten total - exhaustive over the declared bounds. |
| [sq](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L114) | function | See signature and implementation. |
| [presents](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L118) | function | ''c'' is a decorated presentation of ''w'' under squaring. |
| [mix_sum](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L125) | function | A declared MIXING read-out: the modulus of the combined decoration.  Declared, exactly like the modulus itself. |
| [unsigned_decoration_determined](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L131) | function | Over UNSIGNED decorations the modulus determines the decoration: squaring is injective on counts, so a decorated presentation adds no independent carrierwise datum in this square-presentation model. |
| [signed_mixing_separates](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L142) | function | One declared two-coordinate signed-square/mixing witness. |
| [presentation_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L161) | function | Redundancy for the profile question, visibility to the mixing question - both exhaustive over the declared bounds. |
| [read_out](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L198) | function | See signature and implementation. |
| [descends](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L202) | function | Is the squared read-out constant on modulus-blind inputs? |
| [descent_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L213) | function | The classification: descent holds exactly when the cross term vanishes. |
| [climb_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L241) | function | Two former imports are elementary; the third schema is false. |
| [weight_profile_report](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/weight_profile.py#L266) | function | See signature and implementation. |
