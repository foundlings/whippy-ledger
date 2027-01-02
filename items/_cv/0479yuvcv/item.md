id: 0479yuvcv
kind: issue
title: Check adjacent intervals in logical comparison chains
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T02:13:40Z
evidence: qtomluwt
---
manual_range_contains misses 2 scoped indexed diagnostics. Written same-operator left-associated chains of ordered comparisons. Preserve grouping boundaries and existing constant and MSRV guards. Limit fixes to simple integer intervals on names. Exclude custom operators and macro expansions.

- [ ] Recover range_contains.rs lines 71,74 second interval. Compare four MachineApplicable replacements including first and second inclusive and negated pairs. Reject different subjects, mismatched grouping and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9957 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
