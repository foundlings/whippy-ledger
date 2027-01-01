id: 0479o648r
kind: issue
title: Check unsequenced local reads alongside block writes
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:35:39Z
evidence: yumqzvkq
---
mixed_read_write_in_expression misses 4 indexed diagnostics. Direct local assignments inside written blocks with sibling reads in arithmetic, compound assignments and struct updates. Exclude general control flow and macro expansions.

- [ ] Recover ui/mixed_read_write_in_expression.rs lines 14, 18, 33 and 43. Verify exact read locations, local names and closure-internal diagnostics without fixes. Reject shadowed locals, short circuit operators, write-only destinations, address-taking, closure crossings and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9831 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
