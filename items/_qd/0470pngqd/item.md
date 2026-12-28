id: 0470pngqd
kind: issue
title: Check standard trait implementation consistency
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: tqysxksp usnxnkxs
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pngqd` · Reviewed revision `0470pnj6g`

## Scope

Whippy has no checks for `non_canonical_clone_impl`, `non_canonical_partial_ord_impl`, `derive_ord_xor_partial_ord`, `derived_hash_with_manual_eq`, `to_string_trait_impl`, `from_over_into`, `infallible_try_from`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `non_canonical_clone_impl`, `non_canonical_partial_ord_impl`, `derive_ord_xor_partial_ord`, `derived_hash_with_manual_eq`, `to_string_trait_impl`, `from_over_into`, `infallible_try_from` using the pinned Clippy implementations as guidance. Written Clone and ordering methods, conflicting derives and direct conversion implementations. Exclude user-defined traits of the same name. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The `trait_impls` controls passed with original, edited and reversed scans, including suppression and escalation. All 7 checks have verified upstream decisions. The selected comparison found 33 primary sites with 2 misses. The ordinary replay matched 33 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`tqysxksp`](https://github.com/foundlings/whippy/commit/78e0323d11d2), [`usnxnkxs`](https://github.com/foundlings/whippy/commit/18a043875498).
