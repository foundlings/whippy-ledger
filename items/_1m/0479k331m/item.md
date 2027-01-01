id: 0479k331m
kind: issue
title: Check byte counting with filter and count
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:32:38Z
evidence: ymnvllqy
---
naive_bytecount misses 3 indexed diagnostics. Written slice iterator filter/count expressions on u8 with simple closure bindings and equality. Exclude generated chains and custom iterator bodies.

- [ ] Recover ui/bytecount.rs lines 10, 14 and 32. Check MaybeIncorrect bytecount::count replacements including reversed comparison, a computed needle and parenthesized slice. Reject nonbyte slices, copied iterators, non-equality, dependent needles and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9807 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
