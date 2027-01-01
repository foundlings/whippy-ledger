id: 04792j19y
kind: issue
title: Suggest direct null constructors for pointer mutability changes
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:34:26Z
evidence: mmyumsqx
---
ptr_cast_constness misses conversions of standard null pointers. Written standard null and null_mut with explicit pointees and as or cast_mut or cast_const in ui/ptr_cast_constness.rs. Exclude macro expansion and address-of expressions.

- [ ] Recover lines 79,81,83,85. Compare four original examples across both directions and forms. Reject custom null functions from this new rule path, changing pointee and allowed code.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
