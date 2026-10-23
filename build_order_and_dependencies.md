# Build order and dependency interpretation

## Use the generated recipe

[docs/lean_build_order.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/lean_build_order.md) is derived from tracked Lakefiles. It records local path requirements, duplicate package entry points, and special verifier-driven staging. It is a build recipe, not an assertion that the entire estate was freshly rebuilt end to end.

```powershell
python ci/lean_build_order.py --check
python ci/research_index.py --check
python ci/lookup_indexes.py --check
```

These are existing generated-view checks. They do not compile Lean or validate mathematical payloads.

## Order, in practice

1. Build the sealed `lean4/` package alone before dependent packages.
2. Follow each research-to-research require chain so dependencies are available before consumers.
3. Build packages requiring only the base package separately.
4. Build independent packages separately in their own caches.
5. Use a tree's special verifier instead of bare Lake where snapshot sources must first be staged.

Lake builds a local path dependency in that dependency's directory. Parallel builds can therefore share and contend over `lean4/.lake/`; many independent-looking research commands can also consume large memory. The source recipe explicitly favors sequential package builds after prior memory exhaustion. Do not launch all research builds merely because a file list contains them.

## Three kinds of dependency

| Edge | What it records | What it does not prove |
| --- | --- | --- |
| Lake path requirement | Build/import dependency | Semantic equivalence of states or transitions |
| Manifest pin | Exact consumed source identity | Current-head freshness, absent a currentness condition |
| Source mention or JSON path | Reference relationship | That the mentioned artifact was consumed or replayed |

The generated [pin index](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/docs/index/pins.md) and research index expose these relationships. The Wiki per-tree pages list implementation and evidence files rather than guessing a dependency graph from names alone.

## Fresh-clone failures

A missing historical object calls for the correct full-history checkout, not repinning. A missing ignored `sealed/` or `pinned/` module may call for its staging verifier, not a new source copy. A different Lean executable calls for respecting `lean-toolchain`, not editing it. See [Troubleshooting](troubleshooting).
