id: 0478x2w2g
kind: issue
title: Suggest byte literals for short string conversions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:42:56Z
evidence: toosztpk
---
Seven indexed string_lit_as_bytes sites are absent. Written string literals with as_bytes or owned into_bytes. Exclude macro inputs including include_str and generated expressions.

- [ ] Match five direct indexed sites and at least five originals including raw text, escaped literals and the 32-byte boundary. Exclude direct match scrutinees for as_bytes, non-ASCII, longer strings and allowed sites. Require MachineApplicable edits.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
