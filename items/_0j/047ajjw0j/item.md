id: 047ajjw0j
kind: issue
title: Recognize guards returned by calls in match expressions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T09:16:36Z
evidence: zpuzlwko
---
significant_drop_in_scrutinee misses 2 indexed sites in this scope. Match scrutinees using scalar methods through fields on a returned standard guard, and direct scalar dereference of an awaited unwrapped guard. Exclude borrowed results, named guards, custom guard types and non-scalar dereferences.

- [ ] Recover significant_drop_in_scrutinee.rs 387 and 809. Compare both original two-part MaybeIncorrect edits and exclude a named guard. Preserve existing guard assignment and scrutinee controls.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10100 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
