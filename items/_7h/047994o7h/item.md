id: 047994o7h
kind: issue
title: Detect missing borrowed IntoIterator implementations
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T17:48:58Z
evidence: wntkylox
---
iter_without_into_iter is untracked. Written inherent iter and iter_mut on exported local ADTs with resolved slice iterator returns. Exclude generated methods and fix synthesis.

- [ ] Recover ui/iter_without_into_iter.rs lines 8,12,28,32,69,78,82. Reject present implementations, wrong receivers, async, opaque, extra parameters, method generics, private types and allowed cases.
- [ ] Compare shared and mutable original positives and negatives with pinned Clippy for primary spans, messages and levels. Verify default silence and served edits and reversals against clean scans. Document missing suggestions and macro coverage. Preserve all 9677 matches with zero extras, failed inputs or wrong levels. Pass local and fresh gates.
