id: 04794ctgu
kind: issue
title: Replace manual character comparisons with a delimiter binding
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T16:11:38Z
evidence: ruqrxzzx
---
manual_pattern_char_comparison misses comparison against a local character. Written standard str split and splitn closures comparing one parameter with a named character in ui/manual_pattern_char_comparison.rs. Exclude complex predicates and generated expressions.

- [ ] Recover indexed line 21 and two original comparisons in opposite orders. Check exact machine edits to the delimiter name. Reject inequality, unrelated predicates, custom methods and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
