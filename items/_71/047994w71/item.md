id: 047994w71
kind: issue
title: Detect missing inherent iterator methods
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T17:49:06Z
evidence: wntkylox
---
into_iter_without_iter is untracked. Written standard IntoIterator implementations for references to exported local ADTs. Exclude generated impls and fix synthesis.

- [ ] Recover ui/into_iter_without_iter.rs lines 9,17,27,35,86. Reject owned, shadow trait, private, allowed, matching methods via alias or deref including slices.
- [ ] Compare shared and mutable original positives and negatives with pinned Clippy for primary spans, messages and levels. Verify default silence and served edits and reversals against clean scans. Document missing suggestions and macro coverage. Preserve all 9677 matches with zero extras, failed inputs or wrong levels. Pass local and fresh gates.
