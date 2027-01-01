id: 0479i297x
kind: issue
title: Check fallible conversions in From implementations
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:51:19Z
evidence: ytwytklz
---
fallible_impl_from misses 4 indexed diagnostics. Written standard From impls with direct standard panic macros and Option or Result unwrap calls. Exclude generated impls and macro wrappers.

- [ ] Recover ui/fallible_impl_from.rs lines 5, 28, 39 and 59. Emit one diagnostic per impl even with multiple failures, with no replacement. Reject custom From, custom unwrap and panic, unreachable, safe conversions and allowed cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9782 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
