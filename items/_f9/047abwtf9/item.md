id: 047abwtf9
kind: issue
title: Deduplicate unsafe calls passed through macros
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T06:40:13Z
evidence: nzvyyuut
---
multiple_unsafe_ops_per_block misses 4 indexed sites in this scope. Resolve caller-written unsafe calls through format, assert_eq and local declarative forwarding macros. Exclude procedural macros and template-generated operations.

- [ ] Recover multiple_unsafe_ops_per_block.rs lines 326, 338, 356 and 362. Match four original two-operation blocks. Repeated use of a single argument, ignored arguments and lone calls stay quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10023 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
