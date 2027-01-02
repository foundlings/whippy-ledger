id: 047a9up2w
kind: issue
title: Identify unused mutable parameters across an awaited block
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T05:58:09Z
evidence: qnrzkswn
---
needless_pass_by_ref_mut misses 4 indexed sites. Private safe async free functions whose only statement awaits an async block with direct primitive mutations. Identify unused i32 and u32 mutable references. Exclude methods, forwarded references, macros inside awaited blocks and general alias analysis.

- [ ] Recover needless_pass_by_ref_mut.rs 213 and 222 and needless_pass_by_ref_mut2.rs 7 and 16. Match both Unspecified mut removals and keep both-mutated control quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10015 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
