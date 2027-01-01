id: 0479de1a1
kind: issue
title: Check explicit Clone implementations on Copy types
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T19:16:06Z
evidence: orvxuwzu
---
expl_impl_clone_on_copy is untracked in the Clippy catalog. Written local Clone impls on structs and enums with resolved standard trait identity, including lifetime and bounded type parameters. Exclude generated implementations and general cross-crate reasoning.

- [ ] Recover ui/derive.rs lines 13, 39, 52, 65 and 87. Check no edits. Reject union, non-Copy, unrelated Clone, insufficient bounds, packed generic and unsafe-field cases. Respect allow and expect on the type and impl.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9733 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
