id: 0479o5w2h
kind: issue
title: Detect borrowed boxed Any coercions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:35:31Z
evidence: yumqzvkq
---
coerce_container_to_any misses 5 indexed diagnostics. Written direct borrows and simple local references to Box<dyn Any> coerced to shared or mutable dyn Any. Exclude custom dereference chains and generated expressions.

- [ ] Recover ui/coerce_container_to_any.rs lines 9, 12, 15, 18 and 21. Verify exact MaybeIncorrect dereference replacements and mutability in calls and annotated lets. Reject dereferenced values, boxed concrete types, integers and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9831 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
