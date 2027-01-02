id: 047aemma6
kind: issue
title: Recognize write-only vector reassignment
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:35:31Z
evidence: koltvoqm
---
collection_is_never_read misses 2 indexed sites in this scope. Direct local Vec reassignment including self assignment. Exclude compound and projected writes and observed reads.

- [ ] Recover collection_is_never_read.rs 112 and 121. Both original bindings warn without edits. The moved source and later length read stay quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10041 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
