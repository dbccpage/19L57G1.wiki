# Worked examples

Run these Python snippets from the repository root after making `code/` importable. They use the published kernel without modifying any sealed file or artifact. They are educational smoke checks, not the Python-3.14 full validation job.

```powershell
$env:PYTHONPATH = "code"
```

## 1. Supply does not admit; a witness can separate

```python
from derivation.model import (
    EMPTY, Supply, AdmitDatum, AdmitForm, AdmitInst, replay, step, certify
)
from derivation.observe import separable, witness

assert step(EMPTY, Supply("a")) == EMPTY
base_history = (AdmitDatum("a"), AdmitDatum("b"))
base = replay(base_history)
assert base.n_data() == 2
assert not separable(base, 0, 1)

history = base_history + (AdmitForm(1), AdmitInst(0, (0,)))
child = replay(history)
assert separable(child, 0, 1)
assert witness(child, 0, 1) is not None
assert certify(history, child)
assert base.forms == ()
print("supply inert; separation witnessed; replay certified")
```

Two token strings create two datum indices, but without a form there is no context distinguishing them. The later instance supplies the observation. The old immutable state remains unchanged.

## 2. Reproduce the first tied minimum classes

```python
from derivation.candidates import Bounds
from derivation.engine import READINGS, challenge3_report

for reading, expected_classes in zip(READINGS, (3, 5)):
    report = challenge3_report(reading, Bounds(2, 2))
    assert report["mu1"]["minimum_cost"][0] == 2
    assert len(report["mu1"]["iso_classes"]) == expected_classes
    assert len(report["mu2"]["iso_classes"]) == 1
    print(reading.name, "mu1 classes:", expected_classes, "mu2 classes: 1")
```

This runs the finite report at `Bounds(2, 2)`. It does not establish all-arity completeness for every reading or derive `mu2` as the correct preference. Read the report's `uniqueness_scope` fields before citing it.

## 3. Check a committed closed-system export

```python
import gzip
import json
from pathlib import Path
from derivation.export import verify_full_export

payload_path = Path("artifacts/full/closed_L.json.gz")
payload = json.loads(gzip.decompress(payload_path.read_bytes()))
assert verify_full_export(payload)
print("closed L export replay and edge verification passed")
```

The verifier reads this committed payload; it does not regenerate the full artifact set, compare all families, or make externally supplied policies endogenous.

## Continue safely

Use [Candidates](candidates_costs_and_ties), [isomorphism](isomorphism_and_quotients), and [artifacts](artifacts_and_replay) to inspect the next layer. For licensed execution read [Alpha](alpha_harness) and its host trust boundary rather than extending this example with an implicit auto-apply rule.

Fresh execution scope and interpreter are recorded in [Review scope](review_scope_and_findings).
