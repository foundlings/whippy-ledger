id: 0479nijed
kind: issue
title: Flag functions that only map an Option argument
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:22:29Z
evidence: tkrlsmuw
---
single_option_map misses 3 indexed diagnostics. Written functions and methods with an explicit return type and a tail map on a standard Option parameter, including nested empty blocks. Exclude expansions and arbitrary control flow.

- [ ] Recover ui/single_option_map.rs lines 8, 14 and 24. Verify aliases, arithmetic in a mapped call and a nested method body. Reject path callbacks, forwarding closures, nonargument receivers, Result, preceding statements and suppression. No edits.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9826 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
