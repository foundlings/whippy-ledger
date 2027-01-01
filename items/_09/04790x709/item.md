id: 04790x709
kind: issue
title: Check private Rc Mutex types
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:01:17Z
evidence: qymrumuw
---
Four indexed rc_mutex uses are missing. Written standard Rc of standard Mutex in fields and function parameters with default API protection. Exclude macro types and nondefault configuration.

- [ ] Match all four indexed sites and at least two original uses with no edits. Reject public API fields and parameters, custom wrappers, Arc, RefCell and allowed types.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
