id: 0479gn82r
kind: issue
title: Follow active cell variants through associated constants
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:22:08Z
evidence: rykyvpvo
---
declare_interior_mutable_const misses 4 indexed diagnostics. Resolve written union types containing Cell and active enum constructors reached via associated constant paths, including nested generic wrappers. Exclude full const evaluation and general macro expansion.

- [ ] Recover ui/declare_interior_mutable_const.rs lines 64, 103, 116 and 118. Distinguish non-Cell variants, immutable unions, unrelated associated constants and suppressed declarations. Preserve prior cell projection and borrowed-constant controls.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9762 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
