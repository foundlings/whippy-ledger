id: 0478k4zh3
kind: issue
title: Match two-sided primitive conversion guards
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:39:09Z
evidence: vymwmzwm
---
Twelve indexed conversion checks are missing. Signed primitive parameters and locals tested against widened integer limits with &&, via casts and From. Preserve current unsigned cases. Exclude macro operands and complex computed expressions.

- [ ] Recover checked_conversions.rs lines 14,16,21,23,28,30,37,39,44,46,103 and retain the six earlier sites. Compare at least six original conjunctions against pinned Clippy for full spans, levels, messages and MachineApplicable TryFrom fixes. Cover both MIN and min_value(), zero lower bounds and MSRV 1.34. Reject MSRV 1.33, const functions, mixed locals and mismatched target widths.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
