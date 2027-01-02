id: 0479tdc0f
kind: issue
title: Repair repeated receivers in sums of field products
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:21:57Z
evidence: tyyvouxl
---
suspicious_operation_groupings misses 7 scoped indexed diagnostics. Two or three term additions of direct field products where one pair repeats a receiver. Include parenthesized, divided and call argument contexts. Exclude arbitrary nested fields, unary operations and overloaded operator resolution.

- [ ] Recover ui/suspicious_operation_groupings.rs lines 90,96,102,108,122,164,170. Verify exact MaybeIncorrect product replacements on both sides and first, middle and last terms. Reject consistent dot products and sums of squares.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9895 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
