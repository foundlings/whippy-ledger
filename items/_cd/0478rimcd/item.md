id: 0478rimcd
kind: issue
title: Check assertions on Result states
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:49:36Z
evidence: llokqtsz
---
Eight assertions_on_result_states sites missing. Written standard assert invocations on Result is_ok and is_err in statements, tails and match arms, including direct local macro operands. Exclude generated assertions and arbitrary projections.

- [ ] Recover all eight assertions_on_result_states.rs sites. Compare at least five original MachineApplicable replacements against pinned Clippy with exact messages, levels and primary ranges. Verify semicolons and match blocks. Reject debug assertions, messages, unit or non-Debug opposite types and later uses of non-Copy values.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
