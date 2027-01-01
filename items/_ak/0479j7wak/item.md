id: 0479j7wak
kind: issue
title: Check iterator method return types
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:15:01Z
evidence: zzkstzmp
---
iter_not_returning_iterator misses 3 indexed diagnostics. Written inherent and trait iter and iter_mut signatures with resolved return types. Exclude macro expansions and external trait declarations.

- [ ] Recover ui/iter_not_returning_iterator.rs lines 30, 36 and 54. Verify both method names and unbounded associated return types without edits. Reject actual iterators, opaque iterator returns, bounded associated types, trait implementations, free functions and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9801 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
