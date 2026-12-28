id: 0470pnhwm
kind: issue
title: Check empty comparisons and collection access
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: nspuktpv vukmppqr
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnhwm` · Reviewed revision `0470pnk6s`

## Scope

Whippy has no checks for `len_zero`, `comparison_to_empty`, `assert_is_empty`, `get_first`, `get_last_with_len`, `unnecessary_first_then_check`, `unnecessary_get_then_check`, `unnecessary_min_or_max`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `len_zero`, `comparison_to_empty`, `assert_is_empty`, `get_first`, `get_last_with_len`, `unnecessary_first_then_check`, `unnecessary_get_then_check`, `unnecessary_min_or_max` using the pinned Clippy implementations as guidance. Known slices, strings, standard collections, boolean comparisons, indexing methods and written assert macros. Skip custom length and comparison semantics. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The lengths controls passed with original, edited and reversed scans, including suppression and escalation. All 8 checks have verified upstream decisions. The selected comparison found 88 primary sites with 24 misses. The ordinary replay matched 88 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`nspuktpv`](https://github.com/foundlings/whippy/commit/41ddd2484565), [`vukmppqr`](https://github.com/foundlings/whippy/commit/c0515e051ed1).
