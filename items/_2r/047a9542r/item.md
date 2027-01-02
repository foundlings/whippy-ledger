id: 047a9542r
kind: issue
title: Prefer alloc paths for direct standard type reexports
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T05:43:49Z
evidence: xzluzmsm
---
std_instead_of_alloc is untracked, with no indexed controls. Direct std type paths and single imports for String, Vec, Box, Rc, Arc and Cow. Exclude grouped imports, aliases, generated paths, other definitions and general MSRV inference.

- [ ] Match six MachineApplicable std to alloc edits on crate tokens. Exclude shadow std, core types, alloc paths and sync::Mutex. Reject missing evidence.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Require both lints partial. Regenerate catalog and status including limitations. Preserve all 10015 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
