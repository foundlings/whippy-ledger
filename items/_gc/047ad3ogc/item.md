id: 047ad3ogc
kind: issue
title: Count template unsafe operations once per written macro call
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:04:38Z
evidence: plxssyrk
---
multiple_unsafe_ops_per_block misses 4 indexed sites in this scope. Same-file macro_rules templates containing unsafe calls inside unsafe blocks, including calls nested in standard assert_eq. Keep argument operations separate. Exclude proc macros and external templates.

- [ ] Recover lines 396, 407, 413, 430 in multiple_unsafe_ops_per_block.rs. Match four original two-operation blocks. A single repeated template, one nested invocation and a safe argument stay quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10029 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
