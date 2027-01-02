id: 0479v8116
kind: issue
title: Replace intermediate collections followed by pushes and iteration
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:59:41Z
evidence: puwzunmu
---
needless_collect misses 6 scoped indexed diagnostics. Adjacent mutable Vec, LinkedList and VecDeque collect bindings from iterator parameters followed by literal pushes or simple extends then into_iter. Exclude arbitrary side effects, nonadjacent use and other collection types.

- [ ] Recover ui/needless_collect.rs lines 220,232,240,260,267,278. Check exact MaybeIncorrect multipart edits for back, front and mixed extend. Require native reversed push_front order and document pinned Clippy mode source order. Reject heap, extra reads, absent iteration and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9917 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
