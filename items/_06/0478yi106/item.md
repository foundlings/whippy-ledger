id: 0478yi106
kind: issue
title: Check exported exhaustive structs and enums
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:12:11Z
evidence: xtkztolo
---
Three indexed exhaustive_items diagnostics are absent. Written enums and structs with export evidence, including reexports. Exclude generated items and conditional fields.

- [ ] Match all three indexed cases and at least two originals per lint including public reexports. Check MaybeIncorrect insertion with indentation. Exclude hidden, non_exhaustive, private field, default field and allowed cases.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
