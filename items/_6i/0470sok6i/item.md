id: 0470sok6i
kind: task
title: Verify semantic cache replays by request and retain the new extraction evidence
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:56:15Z
discovered_from: 0470oqw4b
evidence: ktkvtusu wqxmwszz
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470sok6i` · Reviewed revision `0470sokdb`

## Scope

The combined gate treats the third question as an added return-type request. It now asks for literal extraction there and the cold reply is falsely rejected. The change and database controls also assume two questions per request.

Update the existing mode replay and fan-out tests to count all expected call questions. Validate identity, spans, receiver, actual resolved method, literal extraction, appended return type, mode, request order and source reuse. Retain all existing hit, eviction, invalidation and cache-disabled comparisons. No cache format change, suppressed worker evidence, new analysis dependency or speed claim.

## Acceptance criteria

Demonstrate the pre-fix mode and question-count failures. Pin a valid original and extended response including literal extraction and reject missing, reordered, incorrect and duplicate entries with Python tests. Require exact clean and cached reports, expected source visits, requested, reused and executed counts for query and database controls through edits, corrupt data and eviction. Run the local and fresh gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

Three response mutations rejected missing or reordered answers. Verified 17 independent mode replays and five client runs, 18 query transitions with a repaired 12-hit zero-lookup repeat and 23 database transitions with 0 full-hit, 3 partial and 9 cold executions.

Reviewed jj changes include [`ktkvtusu`](https://github.com/foundlings/whippy/commit/bcf7a74e0ecf), [`wqxmwszz`](https://github.com/foundlings/whippy/commit/d9016a51c0ba).
