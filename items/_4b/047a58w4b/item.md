id: 047a58w4b
kind: issue
title: Inspect local length APIs through supertraits and aliases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:24:21Z
evidence: qxmtlwxs
---
len_without_is_empty misses 2 scoped indexed diagnostics. Local simple trait chains ending at Sized or a local trait, and public one-hop type aliases of exported local structs. Exclude generics, projections, unresolved imports and cross-file resolution.

- [ ] Recover len_without_is_empty.rs lines 180 and 470. Check named trait and alias diagnostics. Reject inherited is_empty and is_empty implemented on the underlying type.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and absence of suggestions. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9998 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
