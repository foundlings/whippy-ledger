id: 0470pngsk
kind: issue
title: Check conventional public constructors and attributes
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: xrotyxrx ytoqsrun ytyrymno
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pngsk` · Reviewed revision `0470pnjd4`

## Scope

Whippy has no checks for `new_ret_no_self`, `new_without_default`, `self_named_constructors`, `len_without_is_empty`, `misnamed_getters`, `wrong_self_convention`, `double_must_use`, `must_use_unit`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `new_ret_no_self`, `new_without_default`, `self_named_constructors`, `len_without_is_empty`, `misnamed_getters`, `wrong_self_convention`, `double_must_use`, `must_use_unit` using the pinned Clippy implementations as guidance. Constructors, receiver naming, direct getters, public length APIs and result attributes on local inherent implementations. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

## Acceptance criteria

Inspect and record the upstream decision for each name. For every check compare at least one positive and one negative original case against the pinned driver, with exact lint, primary start, multiplicity and level. Include suppression and escalation, and compare complete served reports with clean through an edit and reversal. Select a pinned UI reference for every name. Preserve all prior selected matches without additional selected extras. Run the local and fresh public clone gates. Every check has a real positive, a quiet negative and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The `trait_methods` controls passed with original, edited and reversed scans, including suppression and escalation. All 8 checks have verified upstream decisions. The selected comparison found 80 primary sites with 28 misses. The ordinary replay matched 80 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`xrotyxrx`](https://github.com/foundlings/whippy/commit/209c955978b1), [`ytoqsrun`](https://github.com/foundlings/whippy/commit/1438baed4cbf), [`ytyrymno`](https://github.com/foundlings/whippy/commit/e12f8e6b08a2).
