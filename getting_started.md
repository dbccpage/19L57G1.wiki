# Getting started

## Choose the depth you need

For reading, no build is necessary: start with [Overview](genesis_overview), [Concepts](concepts_and_glossary), and the source-linked [paper guide](papers_and_claim_ledgers). For a computation, begin with the small [worked examples](worked_examples). For a merge-quality local receipt, use the repository's existing runner rather than treating a demo as the full suite.

## Clone with history for verification

```powershell
git clone https://github.com/dbccpage/19L57G1.git
cd 19L57G1
git rev-parse HEAD
git status --short
```

The source links in this Wiki bind `85a83ae7ce64dc2123ff218568a4ecd37e566d33`. A newer clone may legitimately differ. Historical custody checks and staged Lean dependencies can require old Git blobs: a shallow documentation clone is not a sufficient verification checkout. Do not rewrite a pin to compensate for missing history.

## Toolchain and dependencies

The source `.python-version` requests **Python 3.14**. The main paper records the historical 3.14.2 run. Root requirements pin `pytest==9.0.3`, `coverage==7.13.1`, and `mypy==1.19.1`. Use the interpreter you actually provisioned:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Dependency installation needs a package source or an existing cache. It is not itself a local verification pass. Python 3.12 can run the small kernel examples, but that does not satisfy the source contract's Python 3.14 job.

Lean packages pin **`leanprover/lean4:v4.33.0`**. At this snapshot all 97 tracked `lean-toolchain` files agree. Do not replace this with a companion repository's Lean version; sealed and frozen source changes need separate authorization.

## Run the right command

```powershell
python ci/run_gates.py --list
python ci/run_gates.py --fast
python ci/run_gates.py --job python
python ci/run_gates.py --job lean
python ci/run_gates.py --job research
```

`--list` selects and prints commands; it executes none. `--fast` does not run all tests, builds, or research verification. The full runner also needs the toolchains, full history, and a suitable Bash implementation. On Windows it uses Git for Windows Bash; `GATES_BASH` can override the path.

For the separate Alpha slice:

```powershell
cd research/alpha_engine
python verify.py
```

This command has its own nine-step scope and is not a substitute for the entire repository. [Alpha harness](alpha_harness) explains the boundary.

## Import behavior

Pytest configuration adds `code/` to its import path. Ordinary Python programs do not inherit that setting:

```powershell
$env:PYTHONPATH = "code"
```

Use an isolated checkout, retain the exact source SHA and output, and do not stage caches or generated scratch trees. Sources: [configuration](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/pyproject.toml), [requirements](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/requirements.txt), [operating contract](source_contract).
