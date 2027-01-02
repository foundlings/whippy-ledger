id: 047ajjpey
kind: issue
title: Detect temporary lock guards in let conditions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T09:16:29Z
evidence: zpuzlwko
---
significant_drop_in_scrutinee misses 2 indexed sites in this scope. Direct if let on copied first elements and while let on popped integer elements through unwrapped standard guards. Exclude borrowed outputs, named guards, plain vectors, let chains and macros.

- [ ] Recover significant_drop_in_scrutinee.rs 783 and 798. Compare an original two-part MaybeIncorrect if let edit, no while let suggestion, borrowed and named negatives and an ordinary vector.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10100 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
