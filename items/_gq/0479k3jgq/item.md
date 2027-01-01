id: 0479k3jgq
kind: issue
title: Check immutable ref patterns
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:32:54Z
evidence: ymnvllqy
---
ref_patterns misses 3 indexed diagnostics. Written immutable ref bindings in let, match and parameter patterns. Exclude macro expansions and derived implementations.

- [ ] Recover ui/ref_patterns.rs lines 7, 14 and 18. Verify exact parameter and local binding spans and no fixes. Reject generated bindings, mutable ref bindings, ordinary borrows, derived impls and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9807 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
