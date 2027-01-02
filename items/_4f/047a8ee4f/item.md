id: 047a8ee4f
kind: issue
title: Suggest indexing for get and get_mut followed by unwrap
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T05:28:49Z
evidence: rvyuvoko
---
get_unwrap is untracked, with no indexed controls. Written standard slice and Vec get or get_mut calls on path receivers with a single index followed by unwrap. Include immediate dereference and method receiver. Exclude maps, deques, macros and complex receivers.

- [ ] Match five MachineApplicable suggestions including shared, mutable, explicit dereference, Vec and method receiver. Exclude custom get and unwrap_or. Missing evidence must be quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Require both lints partial. Regenerate catalog and status including limitations. Preserve all 10015 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
