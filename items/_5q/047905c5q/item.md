id: 047905c5q
kind: issue
title: Detect whole float literal rounding
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:45:37Z
evidence: tuqrvkru
---
Five indexed unused_rounding uses are missing. Written float literals with ceil, floor and round. Exclude generated expressions.

- [ ] Match five indexed and three original calls with MachineApplicable receiver edits preserving spelling. Exclude fractional, variable, custom, other method and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
