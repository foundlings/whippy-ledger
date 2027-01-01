id: 04793nhf4
kind: issue
title: Recognize ASCII checks through local aliases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:56:52Z
evidence: klmykyqn
---
needless_character_iteration misses predicates forwarding the closure parameter. Written chars all and any predicates with a single immutable local alias in ui/needless_character_iteration.rs. Exclude macro expansion, mutation and multi-step bindings.

- [ ] Recover indexed lines 38 and 44. Match two original all and negated any edits. Exclude changed bindings, effectful blocks, opposite predicates and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
