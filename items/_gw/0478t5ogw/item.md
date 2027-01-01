id: 0478t5ogw
kind: issue
title: Suggest match for ordered comparison chains
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:22:53Z
evidence: uunmzrpx
---
Six comparison_chain sites absent. Written integer if chains, fixed and transposed operands, literals and arithmetic. Exclude generated code and arbitrary expression equivalence.

- [ ] Recover six comparison_chain.rs sites and match three original HasPlaceholders edits, ranges, messages and levels against pinned Clippy. Reject floats, changed operands, unsupported comparisons, const and absent else.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
