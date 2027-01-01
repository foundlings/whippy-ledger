id: 0479nicgu
kind: issue
title: Flag matching length and capacity in raw constructors
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:22:22Z
evidence: tkrlsmuw
---
same_length_and_capacity misses 2 indexed diagnostics. Written Vec and String from_raw_parts calls with repeated local paths, integer literals or simple arithmetic. Exclude generated calls and arbitrary expression equivalence.

- [ ] Recover ui/same_length_and_capacity.rs lines 9 and 22. Check type-specific messages, aliased Vec, literals and repeated addition. Reject distinct locals, repeated function calls, unrelated constructors and suppression. No edits.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9826 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
