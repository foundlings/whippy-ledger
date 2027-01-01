id: 04792itgz
kind: issue
title: Recognize eager Option fallbacks inside blocks and sums
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:34:18Z
evidence: mmyumsqx
---
or_fun_call misses eager calls nested inside ordinary blocks and additions. Option unwrap_or and map_or with ordinary written blocks and arithmetic in ui/or_fun_call.rs. Exclude unsafe blocks, aggregate constructors and macros.

- [ ] Recover lines 395,400,405,411. Compare four original examples including direct function and closure suggestions. Reject custom methods, constant sums, deferred calls and allowed code.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
