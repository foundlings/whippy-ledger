id: 0478u8ced
kind: issue
title: Identify forgotten values needing drop
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:44:52Z
evidence: nuvpsqoy
---
Four mem_forget sites absent. Resolved standard forget calls on concrete drop types and aggregates with drop fields. Exclude unknown generic drop behavior and generated calls.

- [ ] Recover four mem_forget.rs sites. Compare at least four original exact messages, ranges and levels without edits against pinned Clippy including direct destructors, drop fields and aliases. Reject custom functions, references, Copy and plain non-drop types.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
