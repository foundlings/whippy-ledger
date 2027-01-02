id: 047akc8ab
kind: issue
title: Check named floating-point constant arrays
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T09:32:33Z
evidence: nlqxlkzu
---
float_cmp_const misses 1 indexed sites in this scope. Equality and inequality between two named same-type f32 or f64 array constants with explicit element lists, including standard assertion equality. Exclude repeats, computed elements and indexed expressions.

- [ ] Recover float_cmp_const.rs 79. Require two original operator spans and one assertion with the array message and no fixes. Reject all-zero and all-infinite sides, local pairs and ordering. Preserve scalar edits.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10104 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
