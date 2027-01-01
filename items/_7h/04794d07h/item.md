id: 04794d07h
kind: issue
title: Remove qualified default calls for derived unit structs
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T16:11:45Z
evidence: ruqrxzzx
---
default_constructed_unit_structs misses a bracketed type qualifier. Written <Name>::default() for a directly visible derived unit struct in ui/default_constructed_unit_structs.rs. Exclude type inference, explicit trait paths and macro expansion.

- [ ] Recover indexed line 171 and one original case with exact two-part machine removal. Reject inferred types, explicit trait paths, tuple structs, inherent defaults and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
