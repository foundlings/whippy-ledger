id: 0478qnk30
kind: issue
title: Resolve explicit dereference calls
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:31:30Z
evidence: knoszzkn
---
13 explicit_deref_methods sites missing. Written standard Deref and DerefMut methods and qualified calls, including written arguments in format, println and local macros. Exclude generated code, general forwarding and complex chains.

- [ ] Recover all 13 indexed explicit_deref_methods.rs findings including both columns on line 60. Match at least six original MachineApplicable edits with pinned Clippy, messages, primary ranges and levels. Preserve mutability and reference depth. Reject inherent methods, index receivers, chained calls and calls in Deref implementations.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
