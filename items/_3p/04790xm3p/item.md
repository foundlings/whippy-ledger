id: 04790xm3p
kind: issue
title: Check nested string references before Rust 1.82
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:01:31Z
evidence: qymrumuw
---
Six indexed inefficient_to_string calls are missing. Written calls on shared references to str, String and Cow<str> under explicit MSRV. Exclude generated calls and mutable references.

- [ ] Match all six indexed and at least three original sites with exact messages and MachineApplicable dereference edits. Reject single references, custom methods, nonstrings, Rust 1.82 and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
