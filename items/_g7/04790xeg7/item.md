id: 04790xeg7
kind: issue
title: Check visible Error types and aliases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:01:24Z
evidence: qymrumuw
---
Four indexed error_impl_error declarations are missing. Written structs, unions, enums and aliases named Error implementing the standard Error trait. Exclude macro definitions.

- [ ] Match all four indexed sites and two original declarations with exact identifier spans and no edits. Reject private, pub(self), custom traits, unrelated aliases and allowed items.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
