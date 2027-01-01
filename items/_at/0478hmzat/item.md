id: 0478hmzat
kind: issue
title: Count raw pointer and mutable static field projections in unsafe blocks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:47:49Z
evidence: rpywsunn
---
Three authored cases and three indexed cases with raw field addresses are missed. Only written raw addresses through plain named struct fields with an explicit raw pointer dereference or a resolved mutable static as base. Include nested fields. Exclude unions, implicit adjustments, macro expansions and inline assembly.

- [ ] Recover multiple_unsafe_ops_per_block.rs lines 475,497,506. Compare original direct and nested fields with pinned Clippy for full block spans, count in the message, severity and absence of edits. Test mut and const addresses.
- [ ] Reject double counting a nested projection, a safe local projection, direct raw reborrow and direct static address with one other unsafe operation. Compare served edits and reversal with clean scans. Pass check-multiple-unsafe-ops-per-block.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
