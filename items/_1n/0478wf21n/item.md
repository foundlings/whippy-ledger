id: 0478wf21n
kind: issue
title: Report written question mark operators
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:29:37Z
evidence: nyztynmy
---
One indexed question_mark_used finding is absent. Try expressions in written Rust including chains and nested operands. Exclude generated expressions and help notes.

- [ ] Match the indexed site and at least four original sites with pinned Clippy. Exclude optional bounds, explicit matches and allowed sites.
- [ ] Compare original messages, primary ranges, severity and absence of edits. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
