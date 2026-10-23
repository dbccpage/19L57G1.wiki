# Artifacts, determinism, and replay

## What is committed

The artifact area holds deterministic JSON records, small search summaries, compressed full exports, the elaborated-module inventory, and axiom evidence. [All artifact files](files_artifacts) is the complete snapshot inventory. `code/run_*.py` entry points generate the computational families; [topics](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/index/topics.md) maps their outputs.

`run_derivation.py` emits declared bounds, Challenge 0–3 reports, externally extended and closed-system tree summaries, full trees, and computed claim evidence. Each output is meaningful only under the runner's declarations.

## Deterministic format

Exports have sorted JSON keys and no timestamps or environment-dependent fields. Full `.json.gz` records use fixed compression settings and mtime. Byte identity can therefore reveal drift rather than routine timestamp churn.

A full tree is a normalized DAG. It stores root history and edge event deltas rather than repeating an entire history in every node. The creation-edge chain reconstructs each node's reached history. Summaries bind the full export with SHA-256.

## Independent verification

`verify_full_export` reconstructs and checks the export. Creation edges must replay to the stored child. Merge edges need explicit transport bijections. Valid node histories do not excuse invalid alternate edges. A digest is useful only after the referenced payload is actually obtained and checked.

## Regeneration checks both directions

The top-level runner census is `code/run_*.py`, not arbitrary nested Python scripts. Artifact comparison rejects both a committed file that no runner regenerated and a newly generated file absent from the committed set. This catches omissions that a one-way comparison would miss.

Use the existing runner for the full regeneration step. Its path validation, empty-census refusal, scratch isolation, and tracked-artifact protection are preferable to ad hoc cleanup. The contract's manual illustration writes to ignored `artifacts2/`; it must never overwrite `artifacts/` merely to make a comparison green.

```powershell
python ci/run_gates.py --job python --step "Regenerate artifacts"
```

This is a real computational step, not a cheap file-list check. Preserve its exact source SHA, interpreter, command, and result.

## Line endings are evidence

`.gitattributes` marks `prompt/**` and `artifacts/**` as `-text`. A CRLF conversion can change byte-bound evidence even if a text editor displays no visible difference. Deliberate artifact regeneration must follow the governing authorization; do not repair a byte mismatch by broad normalization or repinning.

Source: [export.py](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/code/derivation/export.py), [artifact comparator](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/ci/compare_artifacts.py), and [local runner](local_validation).
