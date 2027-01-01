id: 04793npde
kind: issue
title: Resolve a local closure passed to map before count
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:56:59Z
evidence: klmykyqn
---
suspicious_map misses a pure local closure argument. Written Iterator map then count with one immutable local closure binding in ui/suspicious_map.rs. Exclude macros, function pointers and indirect binding chains.

- [ ] Recover indexed line 9. Match two original pure local closure uses. Reject effectful and shadowed impure closures, custom methods and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
