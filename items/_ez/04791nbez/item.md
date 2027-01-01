id: 04791nbez
kind: issue
title: Check identity matches with simple guards and bound variants
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:15:56Z
evidence: zkzywrxr
---
Three indexed needless_match expressions are missing. Written identity matches with simple boolean path guards or an at-binding and explicit constructor arguments. Exclude generated expressions and effectful guards.

- [ ] Recover lines 261, 268 and 371. Match three original MachineApplicable scrutinee edits. Exclude effectful guards, changed branches, early returns and allowed uses.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
