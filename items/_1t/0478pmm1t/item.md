id: 0478pmm1t
kind: issue
title: Remove redundant copies of owned strings and paths
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:10:31Z
evidence: zsyoszuk
---
Thirty indexed redundant_clone sites are missing. Owned standard String, PathBuf and OsString temporaries and immediately preceding simple String bindings with no other uses, cloned into another let. Exclude general control flow, borrowed sources, projections, user types and macro expansion.

- [ ] Recover redundant_clone.rs lines 15,19,23,27,30,33,36,39. Match at least seven original suffix-only removal edits, primary ranges, levels, messages and MachineApplicable status with pinned Clippy. Reject borrowed sources, later uses including macro arguments, custom methods and Copy values. Preserve lint suppression.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
