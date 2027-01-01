id: 04798c501
kind: issue
title: Remove rest from fully bound struct patterns
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T17:32:55Z
evidence: klkupqvv
---
rest_pat_in_fully_bound_structs is untracked. Written exhaustive struct patterns with all fields present. Exclude generated patterns, non-exhaustive structs and enum variants.

- [ ] Recover lines 23,25,32 of ui/rest_pat_in_fully_bound_structs.rs and three original patterns. Match machine removal of only the dots. Reject incomplete, non-exhaustive, enum and allowed cases. Retain unnecessary_rest_pattern controls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
