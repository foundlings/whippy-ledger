id: 0478wff9u
kind: issue
title: Check untyped wildcard lets with nameable initializers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:29:50Z
evidence: nyztynmy
---
Five let_underscore_untyped diagnostics are absent. Written let statements with worker type evidence including references, generic calls, Result and boxed trait objects. Exclude generated statements and help notes.

- [ ] Match all five indexed sites and five original sites with pinned Clippy. Exclude closure and opaque types, typed lets, assignments and suppressed statements.
- [ ] Compare original messages, primary ranges, severity and absence of edits. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
