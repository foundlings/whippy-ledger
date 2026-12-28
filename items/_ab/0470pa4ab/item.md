id: 0470pa4ab
kind: task
title: Review recently integrated checks against the pinned compiler and Clippy implementations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:47:09Z
discovered_from: 0470oqw4b
evidence: rvrtzplo
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pa4ab` · Reviewed revision `0470pa4aq`

## Scope

Driver examples alone do not show which conditions or shared analysis utilities a written-source check should use. The new rules may miss common cases or emit warnings where upstream deliberately suppresses them.

Review the 131 new Clippy names, the two existing print checks and multi-variant wildcard check updated with them, the two preceding mask checks and the three built-in checks changed in the same series. Use the implementation at the pinned Rust revision, including shared helpers. Link each check to its upstream decision and Whippy evidence. Include a short upstream-use rule in contributor guidance. Exclude nagz source and fixtures, compilation of inspected packages, exact parity and unreviewed code copying. Track independent defects separately.

## Acceptance criteria

Reconcile exactly 136 unique Clippy names and three changed rustc names against the new and edited registry entries and published changes. For every entry record the upstream path and a verified decision location, the corresponding Whippy check and a concrete scope difference or guard. Check all paths and anchors against the pinned tree and working sources. Independently reproduce candidate default-on errors with original controls before changing behavior. Keep the audit and observable limits in reviewed public main and the ledger.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

Reconciled the 136 Clippy checks and three changed built-ins. Verified each local check, upstream path, line and condition against the 1.100 compiler tree. Independent default errors landed as separately reviewed deliveries.

Reviewed jj changes include [`rvrtzplo`](https://github.com/foundlings/whippy/commit/8c623ea9e3f5).
