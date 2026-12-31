id: 04716h71f
kind: issue
title: Recognize imported Hash with both Borrow<str> and Borrow<[u8]>
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
---
The six existing trait controls pass but importing Hash instead of spelling std::hash::Hash loses impl_hash_borrow_with_str_and_bytes at 5:6.

Check the direct use std::hash::{Hasher,Hash} form with two qualified Borrow implementations, a single Borrow and an unrelated local Hash. Exclude general trait alias resolution.

- [ ] Extend scripts/check-trait_contracts.py and run it against both profiles and pinned Clippy. Switch the Hash spelling and remove and restore the byte borrow through the server. One matching impl warning with both borrows for each spelling, none with only str or a local trait, six existing controls retained and identical served and clean reversals.
