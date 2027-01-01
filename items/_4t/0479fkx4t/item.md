id: 0479fkx4t
kind: issue
title: Check reference bindings that add a reference
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:00:57Z
evidence: zqqosnns
---
ref_binding_to_reference misses 5 indexed diagnostics. Written shared ref bindings in double reference parameters, closures and Some match arms with direct uses or local macro arguments. Exclude generated bindings and general macro expansion.

- [ ] Recover ui/ref_binding_to_reference.rs lines [52, 58, 66, 75, 85]. Compare all multipart primary ranges and edits. Reject always-dereferenced bindings, single references, shadows and allowed or expected cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9752 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
