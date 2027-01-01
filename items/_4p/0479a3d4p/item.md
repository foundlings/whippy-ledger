id: 0479a3d4p
kind: issue
title: Detect inherent methods sharing a trait method name
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T18:08:38Z
evidence: xnvsmvos
---
same_name_method is untracked. Written inherent methods on local named types and explicit trait impls including defaults and derived Clone. Exclude secondary notes and other generated methods.

- [ ] Recover ui/same_name_method.rs lines 20,35,46,61 and line 74 twice, once for each trait. Check original shared names, multiple traits and default methods. Exclude unrelated types, associated types, trait-only pairs and allowed methods.
- [ ] Compare original positives and negatives with pinned Clippy for primary spans, messages, multiplicity and levels. Verify default silence and served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve all 9689 matches with zero extras, failed inputs or wrong levels. Pass local and fresh gates.
