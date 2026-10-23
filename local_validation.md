# Local validation: the twelve existing gate families

Genesis does **not** use hosted GitHub Actions CI. This is a permanent author decision, not an outage. `.github/workflows/verify.yml` remains the canonical written list and order of local checks. Its trigger-shaped YAML must not be mistaken for an instruction to turn hosted runs on.

## Canonical runner

```powershell
python ci/run_gates.py
python ci/run_gates.py --list
python ci/run_gates.py --job python
python ci/run_gates.py --job lean
python ci/run_gates.py --job research
python ci/run_gates.py --fast
python ci/run_gates.py --keep-going --workers 8 --receipt run.json
```

Jobs and gate families are different partitions: the runner reads steps from the written workflow. `--step` accepts a regular expression over step names; inspect `--list` first. A selected subset is not a full pass.

## Family map

| Family | Question | Primary entry point |
| --- | --- | --- |
| 1 | Are prompt bytes the pinned inputs? | `ci/check_prompt_hashes.py` |
| 2 | Do transport-document citations bind to Lean sources? | `ci/check_transport_citations.py` |
| 3 | Do root tests pass with independent 95% line and branch thresholds? | Coverage run plus `ci/check_coverage.py` |
| 4 | Does strict typing pass for configured code? | `python -m mypy` |
| 5 | Do all top-level runners regenerate exactly the artifact set? | Runner census plus `ci/compare_artifacts.py` |
| 6 | Do builds, token/axiom checks, declaration audit, and recursive census pass? | Lean job and its helpers |
| 7 | Are tracked skills well formed and authority-null? | `ci/check_skills.py` |
| 8 | Do paper-path cross-references resolve? | `ci/check_paper_citations.py` |
| 9 | Do ledger evidence citations resolve? | `ci/check_ledger_evidence.py` |
| 10 | Are all parked modules correctly wired into audit? | `ci/check_parked_audit.py` |
| 11 | Do registered research checks and estate custody match their declared scope? | Research job, relevant Lean steps, tree verifiers |
| 12 | Does prose-watchlist hit census match its digest pin? | `ci/check_prose_watchlist.py` |

All paths resolve in [Verifier files](files_ci). Family 11 is not “all checks in every research tree.” The generated research table's registration column reads only the research job; the Lean job can independently name a tree's Lean verifier.

## What the runner protects

It rejects unsupported workflow constructs, binds executable commands to the running interpreter, scrubs conflicting tool configuration, and clears stale output files before execution. It detects tracked-artifact rewrites and refuses overlapping runs through a machine lock. On Windows it uses Git Bash and job objects for child cleanup. Full-history availability and interpreter version are part of a proper run.

## Freshness and interpretation

Coverage JSON must exist, enumerate the configured code population, and not predate modified source. A fresh build log must actually contain the expected axiom reports. Research source pins must be read under their own snapshot policies. Never regenerate pins while a live injection is present.

A local receipt should record the exact head, command, environment, selected steps, failures, skips, and output. Hosted check absence never supplies or blocks a receipt. This Wiki adds no gate, changes no pin, and does not claim to have rerun all three jobs.

Primary sources: [runner implementation](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/ci/run_gates.py), [written workflow](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/.github/workflows/verify.yml), [source contract](source_contract).
