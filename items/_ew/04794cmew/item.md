id: 04794cmew
kind: issue
title: Check raw pointer arguments to standard Arc constructors
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T16:11:31Z
evidence: ruqrxzzx
---
arc_with_non_send_sync misses a raw pointer passed to Arc::new. Standard Arc::new with written raw pointer arguments in ui/arc_with_non_send_sync.rs. Exclude custom smart pointers and general auto trait inference.

- [ ] Recover indexed line 41 and two original const and mutable pointer warnings without fixes. Reject shared integer references, custom Arc constructors and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
