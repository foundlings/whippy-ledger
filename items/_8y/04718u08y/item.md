id: 04718u08y
kind: task
title: Resolve Rust variable names before linting ambiguous patterns
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:26:05Z
discovered_from: 0470umq59
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#241](https://github.com/foundlings/whippy/issues/241)

## Scope

The frozen project gained 83 non_snake_case warnings on constants and unit variants. The syntax node for a bare pattern is insufficient to decide whether it binds a new variable.

Use existing worker resolution to check ambiguous bare identifiers. Preserve written item and genuine binding diagnostics, including uppercase and shadowed names. Exclude spelling policy changes, macro expansion parity and fixes.

## Acceptance criteria

Exercise true bindings, imported constants, None, unit variants and a same-name binding in an unrelated scope. Require exact locations and levels against rustc in both profiles, no extra non_snake_case on the frozen project and no regression in scripts/check-rust_names.py. Preserve existing matches in both selected UI profiles and pass the combined local and fresh public gates.

The committed red control fails before the fix. Afterward the positive and quiet cases agree with the driver and clean and warm frozen results agree.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Commit and reproduce the failing control.
- [x] Verify the corrected rule and the frozen project.
- [ ] Verify selected UI profiles and both gates.
- [ ] Land the proof and check the ledger and issue.
