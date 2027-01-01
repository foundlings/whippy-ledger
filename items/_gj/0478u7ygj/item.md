id: 0478u7ygj
kind: issue
title: Check floating point while comparisons
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:44:38Z
evidence: nuvpsqoy
---
Two while_float sites absent. Direct written binary while conditions with two floating point operands. Exclude expansions and compound boolean conditions.

- [ ] Recover both while_float.rs errors. Compare three original float conditions and exact primary ranges, messages, levels and absence of fixes with pinned Clippy. Reject integers, non-loop comparisons, compound conditions and allowed uses.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
