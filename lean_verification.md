# Lean formalization and the axiom boundary

## Toolchain and package

The main package pins Lean **4.33.0**, has no external Lean library dependency in its declared root package, and defaults to both `Derivation` and `ParkedAudit`. The inventory at the reviewed source SHA finds 75 modules under `lean4/Derivation/` and 97 tracked toolchain files across the estate, all pinning the same version.

Those counts are static file populations. This Wiki did not rebuild all research packages and does not reuse an older build as proof of a current whole-repository pass.

## Four different checks

| Check | Population or purpose | Remaining limitation |
| --- | --- | --- |
| `lake build` | Default targets and their import closure | Does not alone elaborate every unimported module |
| Recursive Lean census | Every `Derivation/**/*.lean` module, compared with `artifacts/elaborated_modules.txt` | Does not by itself prove prose matches statements |
| `ParkedAudit` wiring | Modules outside the root import closure are explicitly covered | Top-level audit apparatus is a separate population |
| Declaration-level axiom check | Every constant of every `Derivation` module, including definitions and generated/internal constants | Is not a certification of all top-level or research packages |

The source's root axiom inventory and parked theorem reports are also compared with the committed axiom artifact. The allowed set for the named `Derivation` population is `{propext, Quot.sound}`. **`Classical.choice` is not admitted in that scope.** This is Genesis-specific, not a rule imported into companion repositories.

`ParkedAudit.lean` is top-level apparatus, outside the `Derivation` declaration census; its own helper definitions are informationally reported. Do not advertise the entire directory as choice-free without stating the population.

## Canonical local route

```powershell
python ci/run_gates.py --job lean
```

For understanding the manual steps:

```powershell
cd lean4
lake build
cd ..
```

That abbreviated build is not the complete axiom/census receipt. The contract documents log capture, `ci/check_lean_audit.py`, `ci/check_axiom_report.py`, `ci/check_declaration_axioms.py`, and the recursive census. A cached build emitting no `#print axioms` lines is not a fresh axiom report; force the appropriate audit roots to rebuild before interpreting the log.

## Research packages

Research Lean packages have their own imports, reconstructions, snapshot staging, inventories, and receipt semantics. Some require another local package; some stage ignored `sealed/` or `pinned/` sources from exact old Git blobs. A bare `lake build` in a fresh clone may be the wrong command. Consult [build order](build_order_and_dependencies) and the tree's own reference page.

## Known documentation disagreement

The root README still describes declaration-level checking as unregistered local apparatus and excludes definitions from its broad axiom-clean description. Current `CLAUDE.md` and workflow wiring instead register `check_declaration_axioms.py` in the Lean job. This Wiki follows the current contract and names the mismatch; it does not silently amend the sealed README or inflate the scope to all research.

Sources: [Lean configuration](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/lean4/lakefile.toml), [declaration audit](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/ci/check_declaration_axioms.py), [source contract](source_contract).
