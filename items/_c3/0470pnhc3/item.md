id: 0470pnhc3
kind: issue
title: Simplify iterator transformations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: qmoznmmr ttqmulqr kpvowxtm
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnhc3` · Reviewed revision `0470pnjs9`

## Scope

Whippy has no checks for `filter_map_identity`, `flat_map_identity`, `map_flatten`, `unnecessary_filter_map`, `unnecessary_find_map`, `filter_map_bool_then`, `map_all_any_identity`, `map_clone`, `unused_enumerate_index`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `filter_map_identity`, `flat_map_identity`, `map_flatten`, `unnecessary_filter_map`, `unnecessary_find_map`, `filter_map_bool_then`, `map_all_any_identity`, `map_clone`, `unused_enumerate_index` using the pinned Clippy implementations as guidance. Resolved standard iterator chains and simple identity, clone, Boolean and enumerate closure forms. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The `iterator_maps` controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 92 primary sites with 0 misses. The ordinary replay matched 92 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`qmoznmmr`](https://github.com/foundlings/whippy/commit/9b30b4611447), [`ttqmulqr`](https://github.com/foundlings/whippy/commit/4c6d90247856), [`kpvowxtm`](https://github.com/foundlings/whippy/commit/bff4debc21a3).
