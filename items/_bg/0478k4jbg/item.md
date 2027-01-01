id: 0478k4jbg
kind: issue
title: Check full-range dereferences and slice reborrows
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:38:54Z
evidence: vymwmzwm
---
Ten indexed full-range borrows are missing. Direct full-range borrows on Vec, String, references to these and slices including a mutable method receiver. Exclude custom Deref and macro expansion.

- [ ] Recover all ten deref_by_slicing.rs sites. Compare at least six original replacements including mutable and shared Vec, String, reference depth, slice reborrow and method receiver parentheses against pinned Clippy for full spans, level, message, exact MachineApplicable edits. Reject partial ranges, arrays and ordinary redundant shared slicing. Retain prior redundant_slicing matches.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
