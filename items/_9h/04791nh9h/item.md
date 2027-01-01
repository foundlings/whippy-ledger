id: 04791nh9h
kind: issue
title: Compare borrowed values without standard ownership conversions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:16:02Z
evidence: zkzywrxr
---
Standard From calls and borrowed char comparisons miss cmp_owned. Written String and PathBuf From calls with borrowed str and char references using ToOwned. Exclude macro code and unrelated conversion families.

- [ ] Recover indexed comparison lines 19, 27 and 156. Match four original MachineApplicable operand edits including reversed String, PathBuf and char. Reject custom constructors, incompatible values and allowed comparisons.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
