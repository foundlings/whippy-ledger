id: 047abwk5p
kind: issue
title: Count standard inline assembly in unsafe blocks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T06:40:05Z
evidence: nzvyyuut
---
multiple_unsafe_ops_per_block misses 2 indexed sites in this scope. Standard asm with literal templates and no operands alongside resolved operations. Exclude user macros, global assembly and operand semantics.

- [ ] Recover lines 56 and 66 in multiple_unsafe_ops_per_block.rs. Match the counts in original mixed and two-asm blocks. Single asm and split nested blocks stay quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10023 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
