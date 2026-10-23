# Alpha harness: proposal, evaluation, and authorization

The closeout calls the Alpha reference **READY_WITHIN_DECLARED_SCOPE**. This is a local in-process reference slice, not a network authorization service, an autonomous demand generator, or a refinement-verified implementation. Its source tree is [alpha_engine](research_alpha_engine); the controlling public contract is [ALPHA_HANDOFF.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/ALPHA_HANDOFF.md).

## Public flow

```text
host declares source + target + measure + bounds
                 |
              evaluate --------------> retained classes (evidence only)
                 |                                  |
        host builds License                declared disposition census
                 |                                  |
                 +------------ explore / apply_licensed
                                      |
                         fresh recomputation + binding checks
                                      |
                          new replay-consistent child Node
```

## What each value means

`Proposal` is Supply-shaped; presenting it changes no admitted state. Proposer offerings are never executed. `EvalResult` records the kernel's bounded minimum response classes, costs, members, and bounds; it is evidence, not a License or a grade authorizing application.

The host builds a `License` with `make_license`. It names authorized canonical keys and binds source-history digest, target pair, measure, and bounds. A scope or granter string is a label, not identity authentication. The License is not a seventh event type.

`Node` holds history, regime, and license. Before applying, the driver checks that the parent's history replays to its regime. It checks the License's binding, recomputes the evaluation from the sealed kernel, rejects substituted members or forged evidence, and executes a recomputed member, never the caller's claimed delta.

## Alternative accounting

Declared search policies partition retained keys into explored, pruned, and open. `record_census` refuses a silent drop or a key outside the retained set. `explore` rechecks the census against fresh recomputation and requires authorization for explored keys. A sole class still requires application and authorization; uniqueness never auto-applies.

Outcomes remain typed: child Nodes are admissions; `None` is lack of authorization; an empty bounded result is OPEN beyond bounds; a refusal is an exception; pruned and open keys are not admissions. Leftover collapsed pairs are observations, not a next demand.

## One local verification command

```powershell
cd research/alpha_engine
python verify.py
```

Its nine required steps cover sources, tests, coverage JSON, coverage thresholds, mypy, Lean, computation, handoff demonstrations, and kernel tests. A skipped check fails the command. It contacts no model provider. Live injections are a separate manual activity; the one command does not silently mutate the slice to prove those injections.

## Explicit ceilings

The host still supplies demand, measure, bounds, search policy, authorization, stopping, proposer, persistence, and domain encoding. Endogenous demand and Driver B remain OPEN. The Lean harness does not model the repaired Python license binding or provide `python_driver_refinement`; that is NOT_PROVED. The closeout records residual non-live legacy injections G10/G13/G14 and does not rely on them.

The tree is frozen under the September 28 record. Documentation is not permission to change its API. See [consumer obligations](consumer_integration).
