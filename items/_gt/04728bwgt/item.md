id: 04728bwgt
kind: issue
title: Check matches! on raw-pointer dereferences and nested let-chain guards
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-29T06:10:41Z
discovered_from: 0471u1n2z
evidence: kqyuvpyttmrt
---
Compare written matches! on a raw pointer to Option and a nested let-chain guard. Span ends and fixes remain outside this delivery.

- [x] Run python3 scripts/check-written-matches-pattern.py against pinned Clippy in both profiles. Eleven sites include the raw pointer and exclude the nested guard. Three independent edits gave 10, 10 and 12 findings and reversed cleanly.
- [x] Compare selected native, compatible and denied reports to the previous replay. All diagnostic records match.
