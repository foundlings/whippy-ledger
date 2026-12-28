id: 0470ri67a
kind: task
title: Retain sign risk for wrapping powers with even exponents
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:32:41Z
discovered_from: 0470qnzco
evidence: wwvnprty lnvkuxwp
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470ri67a` · Reviewed revision `0470ri68d`

## Scope

Treating every even power as nonnegative loses warnings when a signed wrapping operation overflows to a negative value. The driver reports wrapping powers separately from ordinary and saturating powers.

For primitive signed `wrapping_pow` cast to an unsigned integer, preserve sign risk at positive even, odd and unknown exponents. Keep a proven zero exponent quiet in native mode and follow the driver in compatibility mode. Preserve method resolution and existing ordinary, saturating and checked behavior. Exclude general symbolic range analysis, custom numeric implementations, expanded calls and edits.

## Acceptance criteria

Use original signed and unsigned controls including an overflowing i8 square, exponent zero, unknown power, standard alternatives and custom methods. Compare primary starts and levels with the driver in Clippy mode and pin the zero-exponent native exception. Prove clean and served reports through a change and reversal, retain existing cast controls and selected locations, and pass both gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

Matched six driver sites then four after edits with the zero exponent distinction in native mode. Reversed reports and selected profiles retained the earlier matches.

Reviewed jj changes include [`wwvnprty`](https://github.com/foundlings/whippy/commit/0c351b9f79e8), [`lnvkuxwp`](https://github.com/foundlings/whippy/commit/a1f38d265e1e).
