id: 0478j6j64
kind: issue
title: Distinguish same, reused and unrelated local shadowing
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:19:39Z
evidence: ulkkxzkr
---
Twenty-six indexed shadowing diagnostics are missed. Written let bindings inside function bodies including direct function parameters as previous bindings, borrows, dereferences, array patterns and closure captures in initializers. Exclude macro-generated bindings, match-arm, conditional and closure parameters as new bindings, and record destructuring.

- [ ] Recover shadow.rs lines 19,21,23,25,31,33,35,37,39,41,43,46,62,68,76,87,128. Compare at least two original positives per shadow lint against pinned Clippy for identifier ranges, messages, levels and no edits. Reject sibling scopes, nested function capture, non-shadowing names and macro-generated bindings.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
