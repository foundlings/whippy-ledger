id: 047a12sb5
kind: issue
title: Check extended floating point remainder expressions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T02:59:07Z
evidence: urrykzpn
---
modulo_arithmetic misses 6 scoped indexed diagnostics. Worker-resolved f16 and f128 variables in remainder and remainder assignment. Exclude constant evaluation at those widths, overloaded operators and macro expansions.

- [ ] Recover modulo_arithmetic_float.rs 23,26,29,57,60,63. Compare six diagnostics with no edits, including reverse direction and compound assignments. Reject unsigned and suppressed cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9966 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
