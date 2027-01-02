id: 047a4k4ak
kind: issue
title: Check opaque new returns with local trait arguments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:10:29Z
evidence: zqoxvrts
---
new_ret_no_self misses 2 scoped indexed diagnostics. Written opaque return bounds on local traits with explicit primitive or unit arguments or associated equality. Exclude qualified traits, unresolved aliases and projections.

- [ ] Recover new_ret_no_self.rs lines 49 and 407. Check associated item and positional trait arguments. Exclude Self and concrete implementor in bounds.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and absence of suggestions. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9994 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
