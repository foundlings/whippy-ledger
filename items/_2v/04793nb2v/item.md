id: 04793nb2v
kind: issue
title: Compare decoded literals in replace and replacen
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:56:46Z
evidence: klmykyqn
---
no_effect_replace misses character and string literals with equal values. Written string receiver calls with character, escaped and raw string literals in ui/no_effect_replace.rs. Exclude macro expansion and constant folding.

- [ ] Recover indexed lines 4 and 13. Compare four original literal matches including escapes and Unicode. Reject changed values, multi-character replacements, custom receivers and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
