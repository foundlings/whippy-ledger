id: 0470qnzco
kind: task
title: Complete the pinned Rust decision map for pre-existing rules
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:15:04Z
discovered_from: 0470pa4ab
evidence: lxospmrq
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470qnzco` · Reviewed revision `0470qnzjw`

## Scope

The first audit covered recent changes. A comparison for the whole prior registry still lacks upstream decision links and scope boundaries for 47 older checks.

Cover exactly the remaining 40 Clippy and seven rustc checks from the 186-rule registry at 4b484199. Use pinned Rust implementation files and local sources. Keep later parallel additions separate. No behavior changes, reimplementation, new parsers, extra dependency edges, nagz internals or third-party code copies.

## Acceptance criteria

Compare the registry and links as sets to require one active local check per name and no missing or duplicated row. Validate each upstream file, line and decision expression at the pinned revision and inspect the corresponding local logic. Record a concrete guard or limitation for all 47. Confirm all 186 original links together, and land the reviewed guide with both gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

Confirmed 40 earlier Clippy and seven earlier built-in entries, with 186 distinct registry names mapped in total. Validated all 186 pinned decision anchors against 146 upstream files and the checks in 178 local files.

Reviewed jj changes include [`lxospmrq`](https://github.com/foundlings/whippy/commit/a35c248e6513).
