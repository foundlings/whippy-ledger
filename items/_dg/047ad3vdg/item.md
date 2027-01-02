id: 047ad3vdg
kind: issue
title: Distinguish union projections from actual unsafe reads
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:04:45Z
evidence: plxssyrk
---
multiple_unsafe_ops_per_block misses 2 indexed sites in this scope. Raw addresses of resolved union fields with local bases, explicit dereferences of raw borrows and reference adjustments through union fields. Exclude complex base expressions and overloaded dereferences.

- [ ] Recover lines 244 and 294 in multiple_unsafe_ops_per_block.rs. Match both original two-operation blocks, keep raw local union projections and single adjusted reads quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10029 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
