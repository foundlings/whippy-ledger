id: 04786knes
kind: task
title: Honor explicit test cfg in disposable UI targets
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:02:27Z
discovered_from: 04786gv0m
evidence: tzsukzns
---
The ordinary UI harness drops three active diagnostics because it treats --cfg test as an ordinary binary.

- [ ] Both disposable UI workspace generators select a test target for standalone --cfg test or --cfg=test and retain existing --test and #[test] behavior. Negative controls include unrelated cfg, test-like names and flags embedded in source strings.
- [ ] Measure all indexed inputs before and after. Only ui/multiple_inherent_impl_cfg.rs may change target. Keep the additional-flag approximation visible, verify five primary sites against pinned Clippy under --cfg test and retain every previous match with zero extras, wrong levels or failed inputs.
- [ ] Run focused Python tests, default gate and fresh clone gate.
