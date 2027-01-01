id: 0478xrn3e
kind: issue
title: Simplify borrowed Option clones
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:56:47Z
evidence: xnryqoyw
---
Three indexed option_as_ref_cloned sites are missing. Written as_ref and as_mut chains ending in cloned on Option values or references. Exclude generated chains.

- [ ] Match all three indexed sites and four original sites including a borrowed Option. Require MachineApplicable clone edits on the method names and intervening tokens only. Exclude custom receivers, copied and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
