id: 0470t55a3
kind: task
title: Retain cache fan-out checks when documentation requires worker evidence
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:05:55Z
discovered_from: 0470qi1b7
evidence: lvmrnypm pymlytpz
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470t55a3` · Reviewed revision `0470t55f3`

## Scope

The expanded scanner requests public reachability and standard Result checks for written return types in observation mode. A cold two-consumer run has 17 normal and 5 test questions. The existing fan-out and eviction controls model only receiver and extraction requests.

Measure and verify the expanded documentation and call question sets in the existing synthetic workspace. Preserve a genuine removed-request and byte-identical restoration, add the separate changed-questions case, and account for provider requests through dependency edits. No scheduling or cache format changes, reduced invalidation expectations, compiled project inputs, or speed claims.

## Acceptance criteria

Show the old counts reject the expanded capture. Check the exact question kinds, expected normal and test reuse and worker source visits through removal, same-span edits, dependency edges, macro reach, signatures and corruptions. Check execution counts on full disk hits and partial reuse with both retained and evicted databases. Preserve clean equivalence and run both gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

Twenty query transitions compared to clean reports. The ordinary and test requests held 17 and 5 questions. The idle repeat reused all 22 with zero source lookups. All 23 database requests passed, with 19 cold executions, 0 on a full disk hit and 9 on either partial hit.

Reviewed jj changes include [`lvmrnypm`](https://github.com/foundlings/whippy/commit/3bbfd2c0258f), [`pymlytpz`](https://github.com/foundlings/whippy/commit/74088ffe7dd0).
