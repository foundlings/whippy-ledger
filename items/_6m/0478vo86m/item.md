id: 0478vo86m
kind: issue
title: Detect standard unimplemented and unreachable calls
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:13:58Z
evidence: mlvyoluu
---
Eight panicking_macros.rs diagnostics are missing. Direct standard unimplemented and unreachable invocations including aliases and qualified calls. Exclude generated calls and macro bodies.

- [ ] Recover all eight indexed sites. Compare at least three original cases per macro with pinned Clippy for exact ranges, messages, severity and no edits. Reject shadowing, unrelated macros and allowed calls. Preserve inherited untracked lint configuration tests.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
