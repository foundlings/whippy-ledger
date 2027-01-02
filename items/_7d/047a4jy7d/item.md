id: 047a4jy7d
kind: issue
title: Check active cfg_attr must_use on unit functions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:10:23Z
evidence: zqoxvrts
---
must_use_unit misses 2 scoped indexed diagnostics. Direct bare must_use payloads inside cfg_attr(all(), ...) on written unit functions. Exclude nontrivial cfg predicates and expanded attributes.

- [ ] Recover must_use_unit_unfixable.rs lines 2 and 6. Check first and last payload positions. Exclude inactive, text-only and value-returning cases.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and absence of suggestions. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9994 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
