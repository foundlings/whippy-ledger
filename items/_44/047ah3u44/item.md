id: 047ah3u44
kind: issue
title: Detect test functions outside cfg(test) modules
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:26:24Z
evidence: zxnuytwl
---
tests_outside_test_module misses 1 indexed sites in this scope. Direct written #[test] free functions in test targets, including plain nested modules. Exclude directly guarded functions, nested cfg(test) modules, helpers and normal targets. Macro expansion and cross-file cfg ancestry excluded.

- [ ] Recover tests_outside_test_module.rs line 10. Verify two original warnings promoted to errors by deny, no edits and quiet negative and normal-target cases.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10060 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
