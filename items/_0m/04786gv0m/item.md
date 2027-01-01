id: 04786gv0m
kind: issue
title: Recognize written multiple_inherent_impl cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:00:15Z
evidence: tzsukzns
---
Whippy misses 15 indexed multiple_inherent_impl diagnostics. Written, same-file local ADTs and inline modules under default scope. Include generic arguments, local lint attributes and test partitions. Exclude generated blocks, multi-file resolution and nondefault scope settings.

- [ ] Match pinned primary spans, levels, messages and absence of fixes in original controls for duplicate blocks, super paths, generics and test partitions. Distinct types, trait impls, allow and expect cases must stay quiet.
- [ ] Recover all 10 ui/impl.rs sites and both ordinary ui/multiple_inherent_impl_cfg.rs sites. Compare all five cfg fixture sites with test enabled and account for inactive cases in the ordinary replay.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9023 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
