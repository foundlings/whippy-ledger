id: 04798cd4c
kind: issue
title: Name omitted accessible fields in record patterns
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T17:33:03Z
evidence: klkupqvv
---
rest_pattern_accessible_field is untracked. Written local struct and enum patterns, destructuring assignment and visible fields of external non-exhaustive structs. Exclude generated patterns and unresolved definitions.

- [ ] Recover seven local indexed sites in ui/rest_pattern_accessible_field.rs and five original positives. Match declaration order and machine edits including insertion before dots for hidden fields. Reject fully listed, private-only, empty and allowed cases.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
