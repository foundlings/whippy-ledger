id: 0478yht09
kind: issue
title: Detect mixed struct field visibility
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:12:03Z
evidence: xtkztolo
---
Four indexed partial_pub_fields diagnostics are absent. Written named and tuple structs, including restricted visibility. Exclude generated and conditional fields and secondary help.

- [ ] Match all four indexed cases and four originals including a zero-width private field span. Exclude homogeneous, empty and allowed structs. Require one finding at the first difference and no edits.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
