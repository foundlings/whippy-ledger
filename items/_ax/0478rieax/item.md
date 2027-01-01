id: 0478rieax
kind: issue
title: Detect matching unwraps in fallible functions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:49:29Z
evidence: llokqtsz
---
Nine unwrap_in_result sites missing. Written standard Option and Result unwrap and expect methods or associated calls inside matching function bodies. Exclude generated calls and closure bodies.

- [ ] Recover all nine unwrap_in_result.rs sites. Compare at least five original findings with pinned Clippy including both container types, method and associated calls, exact primary ranges, messages, levels and no edits. Reject mismatched return kinds, closure and const boundaries, custom methods and suppressed calls.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
