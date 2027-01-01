id: 0478wf9cb
kind: issue
title: Check union representation and zero sized fields
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:29:44Z
evidence: nyztynmy
---
Four default_union_representation diagnostics are absent. Written unions with scalar fields, arrays of known length and unit. Exclude macro expansion, unknown layouts and help notes.

- [ ] Match four indexed and at least three original sites with pinned Clippy including packed unions. Exclude C representation, single payload fields, zero length arrays and suppressed unions.
- [ ] Compare original messages, primary ranges, severity and absence of edits. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
