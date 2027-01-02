id: 047a94xdx
kind: issue
title: Prefer core paths for direct standard type reexports
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T05:43:42Z
evidence: xzluzmsm
---
std_instead_of_core is untracked, with no indexed controls. Direct std type paths and single imports for Ordering, Option, Result, Duration, PhantomData and NonZeroU8. Exclude grouped imports, aliases, generated paths, other definitions and general MSRV inference.

- [ ] Match six MachineApplicable std to core edits on crate tokens. Exclude shadow std, alloc types, core paths and collections::Bound. Reject missing evidence.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Require both lints partial. Regenerate catalog and status including limitations. Preserve all 10015 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
