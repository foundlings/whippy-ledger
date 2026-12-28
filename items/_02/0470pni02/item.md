id: 0470pni02
kind: issue
title: Check vector allocation and mutation
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: txupomtm snkuqzpl yxzpvsvs pmqyrmwq
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pni02` · Reviewed revision `0470pnkbt`

## Scope

Whippy has no checks for `vec_init_then_push`, `reserve_after_initialization`, `vec_resize_to_zero`, `slow_vector_initialization`, `repeat_vec_with_capacity`, `rc_clone_in_vec_init`, `useless_vec`, `extend_with_drain`, `drain_collect`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `vec_init_then_push`, `reserve_after_initialization`, `vec_resize_to_zero`, `slow_vector_initialization`, `repeat_vec_with_capacity`, `rc_clone_in_vec_init`, `useless_vec`, `extend_with_drain`, `drain_collect` using the pinned Clippy implementations as guidance. Standard vector constructors, nearby mutations, literal repetition, slice contexts and clear drains. Include same-spelling negative examples. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The vectors controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 78 primary sites with 3 misses. The ordinary replay matched 78 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`txupomtm`](https://github.com/foundlings/whippy/commit/e2a0cdf0311d), [`snkuqzpl`](https://github.com/foundlings/whippy/commit/34464fe97d3b), [`yxzpvsvs`](https://github.com/foundlings/whippy/commit/2f79008eb0cb), [`pmqyrmwq`](https://github.com/foundlings/whippy/commit/5f6749453a0d).
