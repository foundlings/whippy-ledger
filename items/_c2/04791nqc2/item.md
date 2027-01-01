id: 04791nqc2
kind: issue
title: Recognize swaps on standard vectors and borrowed record fields
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:16:10Z
evidence: zkzywrxr
---
Two indexed manual_swap sequences are missing. Written temporary swaps of Vec indices and disjoint fields behind tuple-held mutable references. Exclude macro expansions, overloaded indexing and implicit custom dereference.

- [ ] Recover indexed lines 65 and 218. Match two original MachineApplicable swap edits and dynamic messages. Reject custom index or dereference, mismatched places and allowed sequences.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
