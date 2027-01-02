id: 047akc043
kind: issue
title: Check named float constants inside standard assertions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T09:32:25Z
evidence: nlqxlkzu
---
float_cmp_const misses 3 indexed sites in this scope. Direct core assert_eq and assert_ne with literal-initialized f32 or f64 constants on either side. Exclude debug expansions, shadow macros and computed constants.

- [ ] Recover float_cmp_const.rs 51, 54 and 58. Require four original scalar assertion spans without fixes, including a message argument. Reject zero, infinity, integer, local-only and shadow controls.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10104 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
