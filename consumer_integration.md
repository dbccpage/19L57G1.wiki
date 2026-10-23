# Consumer integration and its obligations

The Alpha handoff explicitly establishes **no bridge** from any companion engine's state to the sealed `Regime`, in either direction. This page is an integration checklist of stated obligations, not an implementation claim or permission to alter frozen sources.

## What a consumer must supply

| Obligation | Required work | What is not sufficient |
| --- | --- | --- |
| Encoding | Explicit total encoding and purpose-appropriate decoding/faithfulness evidence | A shared five-field layout |
| Domain history | Separate sealed event history from consumer state | Storing arbitrary application data in `Node.history` |
| Demand | Record target, measure, and bounds for every call | Treating leftover pairs or proposer output as self-authorizing demands |
| Authorization | Host constructs each License at its actual declaration | Forwarding a proposer-supplied License or trusting a granter label |
| Evidence | Let the admission path recompute and verify evaluation | Executing a cached representative because its key looks plausible |
| Alternatives | Give every retained class explored/pruned/open disposition | Dropping alternatives or choosing an integer position silently |
| Outcomes | Keep admission, refusal, no authorization, bounded stop, pruning, and OPEN distinct | Mapping every return to a successful domain transition |
| Wording | State candidate space, equivalence, and bounds | Calling a domain answer universally minimum or canonical |
| Reverification | Rerun the slice's verifier after relevant authorized changes | Reusing an old receipt after source drift |

## Trust boundary

Alpha is an in-process library. It trusts the host to create authorization and excludes process compromise, hostile equality/hash overrides, mutation of frozen objects by escape mechanisms, SHA-256 collisions, concurrency, and network/identity authentication. A digest binds a declaration; it does not authenticate an actor.

Persistence, a model provider, an automatic demand loop, a domain-specific solver, and a network credential system are not supplied by the reference handoff. Consumer code must not advertise them as inherited guarantees.

## Proving a useful bridge

At minimum, state the source and target carriers and which observations matter. Then supply a transition map and prove the corresponding replay square. If domain steps are reversible but target admission is monotone, inspect cycle obstructions rather than assuming an isomorphism. If observation is lossy, distinguish observational agreement from exact state recovery.

The [domain-adapter research](research_domain_adapters) provides a separate formal setting for explicit law fields. Its existence does not automatically instantiate an adapter for a particular application.

## Safe initial consumption

Start by reading an immutable snapshot, evaluating one recorded target under explicit bounds, retaining every result, and independently checking replay. Make authorization a separate host decision. Treat any missing map as OPEN until evidence exists. Do not change the sealed or frozen corpus merely to fit a downstream interface.

Source: [ALPHA_HANDOFF.md, sections 11–14](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/ALPHA_HANDOFF.md).
