id: 0478odwgn
kind: issue
title: Handle borrowed Option branches in map_or suggestions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T10:45:36Z
evidence: mvnukmnr
---
Six borrowed or mutable Option branches are missing. Written if let Some with path receivers and shared, mutable or dereferenced scrutinees, ref and mut bindings, literal or borrowed literal fallbacks and binding-only updates. Exclude arbitrary captures, match rewrites and expansion.

- [ ] Recover option_if_let_else.rs lines 29,31,33,40,42,49 retaining all eight prior cases. Compare six original forms including len on a dereferenced Option and mutation through a borrowed payload with pinned Clippy for exact MaybeIncorrect edit text, span, level and message. Reject custom Some, return branches and nested patterns. Preserve Result controls.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
