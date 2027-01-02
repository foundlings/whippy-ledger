id: 0479sh6gp
kind: issue
title: Suggest clone_into for standard str to String assignments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:03:46Z
evidence: qtuzpwpm
---
assigning_clones misses 6 scoped indexed diagnostics. Direct str parameter method and ToOwned function calls into initialized String parameter, dereferenced mutable reference or doubly dereferenced Box and custom DerefMut wrapper. Exclude aliases, macros and unrelated Clone paths.

- [ ] Recover ui/assigning_clones.rs lines 231,236,258,263,268,273. Check exact Unspecified replacements for both call forms, borrowed destinations, Box and custom derefs. Reject source alias, uninitialized binding, inherent method and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9879 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
