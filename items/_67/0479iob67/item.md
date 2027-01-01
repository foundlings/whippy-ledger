id: 0479iob67
kind: issue
title: Check raw pointer casts that increase required alignment
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:03:36Z
evidence: zoossvok
---
cast_ptr_alignment misses 4 indexed diagnostics. Written raw pointer as casts and explicit pointer cast methods with resolved layouts. Exclude arbitrary expansions and cfg-dependent aliases.

- [ ] Recover ui/cast_alignment.rs lines 11, 14, 18 and 21. Compare const and mutable pointer messages with exact source and target types and alignment byte values, no edits. Exclude equal or decreasing alignment, unit, c_void, unaligned reads and writes via methods or functions, and allowed cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9790 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
