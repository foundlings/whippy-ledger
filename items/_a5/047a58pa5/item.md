id: 047a58pa5
kind: issue
title: Detect never-typed panic arguments in direct calls
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:24:14Z
evidence: qxmtlwxs
---
diverging_sub_expression misses 2 scoped indexed diagnostics. Written direct function arguments using unqualified panic with worker proof of never type. Exclude deferred closures, todo and macro-generated call sites.

- [ ] Recover issue-7447.rs lines 26 and 29. Check two panic calls at written invocation spans, reject todo, ordinary arguments and deferred panic.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and absence of suggestions. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9998 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
