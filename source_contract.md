# Source contract and sealed boundaries

The current [AGENTS.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/AGENTS.md) is the short contract; [CLAUDE.md](https://github.com/dbccpage/19L57G1/blob/85a83ae7ce64dc2123ff218568a4ecd37e566d33/CLAUDE.md) is the detailed authority. This Wiki is a derivative explanation, never a competing policy source.

## The seal

| Surface | Treatment |
| --- | --- |
| `prompt/` | Immutable supplied inputs; exact bytes are pinned |
| `paper/` | Sealed whole; no invented subdirectory exception |
| `code/` | Sealed whole; computational language and runners |
| `lean4/Derivation/` | Sealed proof modules |
| `lean4/Derivation.lean` | Explicitly included root file |
| `artifacts/` | Sealed deterministic outputs and inventories |
| `research/` | Outside the derivational seal; individual write roots, pins, and freezes still apply |
| `CLAUDE.md` | Contract amendments are the author's act, not an agent's |

Reading sources to describe the published experiment is not continuing its blind derivation. This Wiki does no new research inside the seal and does not feed its explanations back into the frozen experiment.

## Vocabulary and citations

The September 23 ruling permits explicitly classified supplied vocabulary in research outside the seal. It does not permit introducing external theory or project architecture as input to the sealed derivation. The six existing fenced paper comparisons remain historical in their recorded positions; they are not permission to extend comparison inside the seal. External citations remain prohibited by the source repository's contract.

The Wiki therefore points to repository sources, not an imported literature or outside target theory. No scanner population or identifier firewall is changed.

## Separate research freeze

The September 28 author-approved closeout freezes the specific trees and files bound by its final manifest, including Alpha and the second-derivation material. “Outside the seal” does not mean “editable now.” Read [Second derivation and freeze](second_derivation_and_freeze) before proposing any such change.

## Authority and operational policy

- Hosted CI is permanently disabled. The workflow YAML is a written local verification contract, not a request to enable Actions.
- The author merges source-repository pull requests unless explicitly authorizing an agent. PRs target `main` directly, never an unmerged topic branch.
- A source receipt binds a population and snapshot. It cannot create a mathematical proof, an authorization, or a cross-carrier equivalence.
- Wiki publication changes the separate Wiki Git repository only. It does not unfreeze source files or count as a source-repository research result.

Historical contract text is preserved in `docs/claude_md_history.md`; it is history, not the current contract. When prose conflicts, check the current contract, dated correction, and exact snapshot rather than choosing the most convenient sentence.
