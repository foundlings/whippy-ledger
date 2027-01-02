id: 047a3u30e
kind: issue
title: Identify eager standard map indexing in Option unwrap_or
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T03:55:18Z
evidence: tnvwqvrn
---
or_fun_call misses 2 scoped indexed diagnostics. Direct Option unwrap_or indexing standard HashMap or BTreeMap with resolved evidence. Exclude unrelated fallback expressions and other receivers.

- [ ] Recover or_fun_call.rs lines 136,139. Compare both placeholder edits. Reject vector, array and already lazy defaults.
- [ ] Compare original controls with pinned Clippy for start positions, messages and levels. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9987 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
