id: 0470pnhg8
kind: issue
title: Check standard Option and Result transformations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: rykwnqnp wovtkony
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnhg8` · Reviewed revision `0470pnjzy`

## Scope

Whippy has no checks for `map_or_identity`, `option_map_or_none`, `result_map_or_into_option`, `option_filter_map`, `bind_instead_of_map`, `some_filter`, `unnecessary_map_on_constructor`, `or_then_unwrap`, `option_zip_none`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `map_or_identity`, `option_map_or_none`, `result_map_or_into_option`, `option_filter_map`, `bind_instead_of_map`, `some_filter`, `unnecessary_map_on_constructor`, `or_then_unwrap`, `option_zip_none` using the pinned Clippy implementations as guidance. Resolved Option and Result conversions, constructor and identity closures and simple default chains. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The options controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 56 primary sites with 5 misses. The ordinary replay matched 56 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`rykwnqnp`](https://github.com/foundlings/whippy/commit/750c6dce7c04), [`wovtkony`](https://github.com/foundlings/whippy/commit/4b16cd8adcdb).
