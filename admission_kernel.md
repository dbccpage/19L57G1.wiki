# The admission kernel

## The state

`Regime` is a frozen Python dataclass with five fields:

| Field | Representation | Meaning |
| --- | --- | --- |
| `data` | Tuple of strings | Presentation tokens in admission order |
| `forms` | Tuple of integers | Arity at each form index, always positive for valid admissions |
| `insts` | Frozen set of `(form, args)` | Admitted positive instances |
| `rules` | Frozen set of form indices | Forms with the uniform all-tuples rule |
| `reqs` | Frozen set of ordered pairs | Persistent imposed separation requirements |

`EMPTY` has no admitted data, forms, instances, rules, or requirements. These datatypes are apparatus implementing the declared object language.

## The six events

| Event | Effect | Refusal or idempotence boundary |
| --- | --- | --- |
| `Supply(token)` | Returns the same regime | Never admits the token |
| `AdmitDatum(token)` | Appends a new token | A previously admitted identical token is not duplicated |
| `AdmitForm(arity)` | Appends a form | Rejects arity below one |
| `AdmitInst(form, args)` | Inserts an instance | Rejects unknown forms, wrong arity, or out-of-range data |
| `AdmitRuleAll(form)` | Adds the form's uniform rule | Rejects an unknown form |
| `Impose(i, j)` | Adds the persistent requirement | Requires `0 <= i < j < n_data` |

`step(r, event)` returns a new state or raises `AdmissionError` for an ill-formed admission. State representation does not make every requirement immediately satisfied: `Impose` records an obligation, while observation and response evaluation determine satisfaction.

## Replay and certification

`replay(history, base=EMPTY)` folds `step` over the event history. `certify(history, claimed)` checks equality with that replay. A state claimed without its history is not a certified reached state. A history digest binds bytes or a representation; it does not prove that a claimed domain interpretation is faithful.

The Python language retains presentation strings for deduplication. Lean's core is a token-erased abstraction. There are executable checks and scoped erasure results, but the closeout does not claim a general Python-driver refinement theorem. See [Lean verification](lean_verification).

## Reading order

1. `model.py`: state, events, step, replay.
2. `observe.py`: contexts, plugging, profiles, separation witnesses.
3. `candidates.py`: delta grammar and bounded minimum-response search.
4. `iso.py`: implemented equivalence and keys.
5. `engine.py`: readings, challenge analyses, closure/supply policies, tree search.
6. `export.py`: deterministic records and independent replay checks.

The remaining computational modules are studies layered on this core. They are indexed in [Python module reference](python_module_reference), including source descriptions and public definition locations.

Primary source: [model.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/model.py). Try the [worked examples](worked_examples) before interpreting a larger research carrier as this state.
