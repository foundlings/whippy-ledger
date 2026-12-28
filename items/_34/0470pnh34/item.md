id: 0470pnh34
kind: issue
title: Detect arithmetic identities and impossible comparisons
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: wmoywrtk znktmvxw
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnh34` · Reviewed revision `0470pnjmr`

## Scope

Whippy has no checks for `absurd_extreme_comparisons`, `erasing_op`, `identity_op`, `neg_multiply`, `panicking_overflow_checks`, `implicit_saturating_add`, `implicit_saturating_sub`, `redundant_comparisons`, `impossible_comparisons`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `absurd_extreme_comparisons`, `erasing_op`, `identity_op`, `neg_multiply`, `panicking_overflow_checks`, `implicit_saturating_add`, `implicit_saturating_sub`, `redundant_comparisons`, `impossible_comparisons` using the pinned Clippy implementations as guidance. Primitive integer and Boolean expressions with known literal or type bounds, comparisons, zero and one identities and short-circuit chains. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The operators controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 186 primary sites with 13 misses. The ordinary replay matched 186 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`wmoywrtk`](https://github.com/foundlings/whippy/commit/90693529fde9), [`znktmvxw`](https://github.com/foundlings/whippy/commit/6021f4d84477).
