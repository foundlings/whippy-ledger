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
---
The written variant controls landed but check-written-matches-pattern.py lacks the raw-pointer positive and nested let-chain quiet case.

Written builtin matches! only, with Boolean patterns or standard Option, Result, Poll and IpAddr variants and discarded payloads, one ordinary guard, and written raw-pointer dereference. No rewrites or fixes, custom macros or enums, or-patterns, let chains, or changes to if let and match paths. Exclude changes outside these named cases and unrelated rule expansion.

- [ ] Extend scripts/check-written-matches-pattern.py with a dereferenced raw pointer and a nested let-chain guard. Compare exact driver starts and levels in both profiles, then edit and revert through the server. Retain existing cases and selected matches and run both public and local gates. One dereference positive, zero nested guard reports, identical clean and served outputs and no prior location losses.
