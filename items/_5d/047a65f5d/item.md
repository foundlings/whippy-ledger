id: 047a65f5d
kind: issue
title: Detect temporary lock guards on both sides of match assignments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:42:45Z
evidence: wkntskmu
---
significant_drop_in_scrutinee misses 4 scoped indexed diagnostics. Written match assignment or compound assignment to or from a scalar field of an unwrapped standard temporary guard. Exclude custom and named guards, other control flow and expanded assignments.

- [ ] Recover significant_drop_in_scrutinee.rs 536,543,550,557. Compare four two-part edits for both operand positions and exclude ordinary fields and named guards.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and MaybeIncorrect suggestions. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10002 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
