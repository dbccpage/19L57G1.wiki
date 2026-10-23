# Engine, policies, and frontiers

## Two readings are carried

Reading **L** admits only on explicit retention. Reading **F** also admits the initial inscription at genesis. In the Challenge-3 fixtures L targets `(0, 1)` and F `(1, 2)`. These are separate event histories, not labels attached after one shared search.

The source carries both because the challenge text leaves the admission reading underdetermined. A preferred result is not a reason to discard a reading.

## Two continuation components

The **pair-separation closure policy** reissues the separation pattern on collapsed pairs, one branch per automorphism orbit. It reads profiles and automorphisms, not token glyphs. It supplies no new goal kind or datum by itself.

The **external continuation policy** supplies and admits a new opaque token. It is separately declared. Runs with `supply=False` are the closed-system baseline. A result requiring external supply must not be advertised as an endogenous generator.

## Bounds and stopping

The main paper records two-item deltas, concrete form arities up to two, fifteen requested transition steps, pre-expansion node guards of 1,200 for `mu1` and 3,000 for `mu2`, and a 100,000-bijection search budget. The guard is checked before expansion: an expansion already in progress can finish beyond that numerical guard. It is not a strict global node cap.

“Fifteen steps” also does not mean fifteen separation responses: a step may be a response or external supply. The source ledger names this distinction explicitly.

| Recorded condition | Safe reading |
| --- | --- |
| Fixed-point/terminal branch | The declared policy has no next challenge/response of that kind |
| Round completion | The requested finite horizon was reached |
| Guard frontier | Exploration stopped because of its resource guard |
| OPEN | The branch is unresolved at its stated scope |

The exact status vocabulary belongs to the source engine/export format. Research engines can have different terminal tags; do not reinterpret them through this table without checking their definitions.

## Closed versus externally extended results

For a fixed finite datum set, the declared separation closure reaches an all-pairs-separated fixpoint under its stated result. Reaching a finite depth with an external supply policy does not prove an unbounded tree. Research in [ignition](research_ignition), [unboundedness](research_unboundedness), and [endogenous demand](research_endogenous_demand) tracks those additional questions separately.

Sources: [engine.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/engine.py), [main paper](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/paper/paper.md), [runner](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/run_derivation.py).
