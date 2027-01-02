id: 047a6we7x
kind: issue
title: Suggest const for borrowed array identity methods
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:57:54Z
evidence: mzltqnop
---
missing_const_for_fn misses one scoped indexed diagnostic. Inherent methods with shared self returning the sole borrowed array parameter unchanged and a const usize length parameter. Exclude trait methods, side effects, complex bodies and generated code.

- [ ] Recover could_be_const.rs line 18. Match two MachineApplicable insertions for public and private methods. Keep trait and printing cases quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10013 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
