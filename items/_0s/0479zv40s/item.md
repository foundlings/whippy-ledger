id: 0479zv40s
kind: issue
title: Recognize matching borrowed IntoIterator on local containers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T02:34:14Z
evidence: uzyyrrpo
---
explicit_iter_loop misses 3 scoped indexed diagnostics. Direct loops over local containers with matching shared or mutable IntoIterator iterator type. Exclude macros, adapters and unresolved or mismatched implementations.

- [ ] Recover explicit_iter_loop.rs 157,159,163. Compare MachineApplicable shared, mutable and already borrowed edits. Reject adapter chains, mismatched iterator types and missing IntoIterator.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9961 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
