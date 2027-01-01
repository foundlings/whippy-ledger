id: 0478kwh0s
kind: issue
title: Recognize reference-valued pointer casts
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:54:37Z
evidence: vxmqxzkr
---
Eleven reference casts are missing from ref_as_ptr.rs. Named reference locals, parameters and tuple fields with primitive, str and slice pointees, inferred or written pointer targets and chained casts. Exclude macros and aliases.

- [ ] Recover all eleven missing sites at lines 124 through 172 and retain all earlier ref_as_ptr sites. Compare at least six original shared and mutable cases against pinned Clippy for spans, level, message and suggestions including target inference. Reject raw pointers, integer operands and MSRV 1.75. Preserve borrow_as_ptr precedence.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
