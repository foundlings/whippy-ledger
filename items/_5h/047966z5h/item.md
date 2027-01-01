id: 047966z5h
kind: issue
title: Recognize indexed primitive vector addition assignments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T16:49:04Z
evidence: rpvqqoxq
---
assign_op_pattern misses ui/assign_ops.rs line 40. Direct primitive integer Vec elements with repeated identical literal target index and distinct literal source index on the same local. Exclude dynamic indices, other operators, generic and const implementations.

- [ ] Recover line 40 and two original indexed additions with exact MachineApplicable fixes. Keep Wrapping, changed left index, repeated target and allowed controls silent. Retain check-assign-standard.py behavior.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
