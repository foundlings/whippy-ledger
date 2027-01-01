id: 0479p391v
kind: issue
title: Check references to empty enums
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:54:24Z
evidence: vutqoyms
---
uninhabited_references misses 2 scoped indexed diagnostics. Written return references and explicit dereferences of empty enums including aliases and Infallible. Exclude macros and recursively uninhabited aggregates.

- [ ] Recover lines 3 and 23 of ui/uninhabited_references.rs. Check shared and mutable return references, distinct dereference message and no fixes. Reject inhabited values, nested Option and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9840 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
