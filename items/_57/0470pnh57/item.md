id: 0470pnh57
kind: issue
title: Detect iterator step and loop mistakes
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: sqzpqtwu mxvlwrxt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnh57` · Reviewed revision `0470pnjny`

## Scope

Whippy has no checks for `iter_next_loop`, `iter_skip_zero`, `iterator_step_by_zero`, `iter_nth_zero`, `iter_skip_next`, `iter_nth`, `filter_next`, `while_let_on_iterator`, `for_unbounded_range`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `iter_next_loop`, `iter_skip_zero`, `iterator_step_by_zero`, `iter_nth_zero`, `iter_skip_next`, `iter_nth`, `filter_next`, `while_let_on_iterator`, `for_unbounded_range` using the pinned Clippy implementations as guidance. Resolved standard iteration steps, direct next loops, while-let loops and unbounded ranges. Exclude unrelated custom methods. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The `iterator_steps` controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 76 primary sites with 2 misses. The ordinary replay matched 76 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`sqzpqtwu`](https://github.com/foundlings/whippy/commit/b3b09cf11993), [`mxvlwrxt`](https://github.com/foundlings/whippy/commit/7e5475a647ad).
