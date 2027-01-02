id: 047aiv19e
kind: issue
title: Check const stability through local function items
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T09:02:06Z
evidence: zwlusvnv
---
incompatible_msrv misses 1 indexed sites in this scope. Const calls through a local binding inferred as a standard function item under written MSRV. Exclude runtime calls, ordinary path reads, function pointers, closures and nonstandard callees.

- [ ] Recover incompatible_msrv.rs line 175. Compare the original local function call at the callee span with no edits. Exclude runtime, supported and shadow controls. Verify existing version-policy controls.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10096 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
