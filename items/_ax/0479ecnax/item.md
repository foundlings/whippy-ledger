id: 0479ecnax
kind: issue
title: Check bounded loops indexing constants, statics and tuple fields
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T19:35:42Z
evidence: yuxoqpnp
---
needless_range_loop misses 3 indexed diagnostics. Extend bounded range-loop evidence for direct named const and static arrays, and tuple-field arrays on local values. Exclude generated loops, general nested projections and arbitrary Index implementations.

- [ ] Recover ui/needless_range_loop.rs lines 29, 35 and 275. Compare multipart HasPlaceholders edits for the three read-only forms. Keep shadowed indices, multiple collections, custom indexing, direct copies and allowed loops quiet. Preserve all existing range-loop controls.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warning and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9743 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
