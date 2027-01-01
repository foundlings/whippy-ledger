id: 0478rit6j
kind: issue
title: Return explicit errors without question marks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:49:43Z
evidence: llokqtsz
---
Eleven indexed try_err sites missing. Direct standard Err propagation in Result functions, inferred closures, Poll of Result and Poll of optional Result. Exclude generated expressions, procedural macro inputs and unstable try blocks.

- [ ] Recover try_err.rs lines 18,29,50,70,128,131,140,150. Compare at least five original MachineApplicable edits with pinned Clippy including exact messages, levels, primary ranges, conversion, existing return and Poll wrapping. Reject ordinary fallible calls, fake constructors and suppressed cases. Record the three excluded macro sites.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
