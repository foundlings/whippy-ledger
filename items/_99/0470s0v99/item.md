id: 0470s0v99
kind: task
title: Match checked power extraction in the Clippy cast profile
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:43:00Z
discovered_from: 0470ri67a
evidence: rtxytsuq tztwkpom tmuystzk
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470s0v99` · Reviewed revision `0470s0vd2`

## Scope

A pinned driver probe reports signed `checked_pow`(2).unwrap() before an unsigned cast, while native Whippy proves the successful result nonnegative. The compatibility profile currently also suppresses this driver finding.

Restrict to resolved signed primitive `checked_pow` extracted by direct standard Option unwrap or expect and converted to an unsigned primitive. Measure the driver for zero, positive even, odd, variable and nonnegative base cases. Keep native even-power reasoning and ordinary powers. Exclude transformations after extraction, procedural macros, custom providers, range analysis and fixes.

## Acceptance criteria

Pin the observed primary sites and levels for both extraction forms, including zero, even, odd, runtime and nonnegative base controls plus unsigned and ordinary comparisons. Require clean and served parity after swapping powers and restoring them in both profiles, retain the wrapping and sign-arithmetic controls and every selected site, and pass both full gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The driver matched 8 initial and 9 edited starts. Native matched 5 and 7 by profile. Each preserved its reversal and all 12 earlier arithmetic locations.

Reviewed jj changes include [`rtxytsuq`](https://github.com/foundlings/whippy/commit/3efa7cad5d6f), [`tztwkpom`](https://github.com/foundlings/whippy/commit/13b25ef9235b), [`tmuystzk`](https://github.com/foundlings/whippy/commit/bd2f4398c3f5).
