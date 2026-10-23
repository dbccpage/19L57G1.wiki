# Research verification and custody

## Start with the tree, not a guessed universal command

Research programs use different CLI conventions. A `verify.py`, `verify_sources.py`, `verify_pins.py`, `source_manifest.py`, `run.py`, or `verify_lean.py` filename is not a promise that it accepts `--check` or performs the same job as a neighboring copy. Read its tree's README/STATUS and argument parser first. Wiki references enumerate the exact entry points and link their source.

## Registration has more than one axis

The canonical generated table in [research/README.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/research/README.md) marks a tree “workflow (gate 11)” only from executable path mentions in the **research job**. Lean-only registration can exist in the Lean job without changing that column. A parked mark is a dated maintenance disposition, not a recent verifier result.

The custody census runs individual tree custody verifiers and compares the outcome set with `ci/tree_custody_pin.json`. The snapshot records an expected failure for `described_replay/verify_pins.py`: `ValueError: pin injection source_census did not recover`. A recorded red is **not excused or converted into PASS**. The ratchet makes a new red or stale pin visible; it does not judge every verifier's logic.

## Source history and staging

Some checks read exact old blobs from Git history; a shallow clone cannot supply them. Some Lean verifiers stage source files into ignored snapshot directories before building. Missing staged imports are not a reason to copy a convenient current module or weaken a manifest.

The current pin policy distinguishes historical identity from current HEAD drift. A source can match its frozen blob while the repository's present version differs. A tree's own inputs can remain strict. `--require-current` is a different question where the verifier implements it.

## Why copied verifiers are retained

The research README records a deliberate isolation choice: trees pin different baselines and keep separate guards instead of depending on one mutable common checker. This buys independent trust boundaries at the cost of copy drift. Do not “deduplicate” them as an incidental documentation cleanup.

`research/house_diff.py --families` and `--logic` provide visibility into copy families and syntax-level logic differences. The scaffold checker identifies known template patterns. These tools read populations; a clean comparison is not proof that every shared copy is correct.

## Generated indexes

The existing maintenance tools are `ci/research_index.py`, `ci/lookup_indexes.py`, `ci/lean_build_order.py`, and `ci/check_tree_custody.py`. Check modes and generated views should be used rather than hand-editing a table. Their write/repin modes are deliberate author-governed maintenance acts, never a shortcut around a failing check.

This Wiki introduces only separate documentation. It adds no verifier, scanner population, research tree, CI step, or development gate to Genesis.
