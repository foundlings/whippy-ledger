id: 047aiuudp
kind: issue
title: Map MSRV errors to macro arguments and selected local templates
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T09:01:59Z
evidence: zwlusvnv
---
incompatible_msrv misses 3 indexed sites in this scope. Source-mapped direct standard calls in assertion arguments and same-file invoked declarative templates under written MSRV. Exclude generated standard internals, uninvoked templates, external templates, proc macros and recursive expansion.

- [ ] Recover incompatible_msrv.rs lines 16,69,76. Compare original assert_eq method, assert path and selected local template diagnostics with no edits. Exclude supported overrides, older APIs and uninvoked templates.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10096 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
