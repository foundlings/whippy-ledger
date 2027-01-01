id: 0478zch02
kind: issue
title: Compare borrowed Options to referenced None
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:29:22Z
evidence: uzkownuw
---
Three indexed partialeq_to_none reference cases are missing. Written equality and inequality against referenced None, including reversed operands and shared references. Exclude macro expansions and custom deref rewrites.

- [ ] Match all three indexed misses and four original cases with MachineApplicable is_none or is_some edits. Reject shadowed None, custom comparisons, ordering and allowed uses. Preserve original direct findings.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
