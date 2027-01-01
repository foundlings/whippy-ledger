id: 047966q8y
kind: issue
title: Match explicit allocators in vec_box
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T16:48:55Z
evidence: rpvqqoxq
---
Three allocator cases are missed by vec_box. ui/vec_box_sized.rs lines 41,45,49. Explicit Global in either position and equal concrete allocators. Exclude general alias normalization, custom thresholds and generated types.

- [ ] Recover the three indexed cases and three original cases with the exact Unspecified Vec payload edits. Reject mismatched allocators, oversized payloads and allowed items. Preserve existing vec_box findings.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
