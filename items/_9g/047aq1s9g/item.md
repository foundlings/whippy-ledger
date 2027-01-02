id: 047aq1s9g
kind: issue
title: Check const readiness of empty standard strings and vectors
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T11:08:32Z
evidence: nlquqnmz yuwoupus vwyvsrnl zpyskltx
---
Check direct standard String::new() and inline and moved Vec::new() initializers in inherent Self constructors.

- [ ] Compare resolved cases, shadows, MSRV and served reversals with pinned Clippy.
- [ ] Recover all three indexed sites and retain prior matches. Run both gates.
