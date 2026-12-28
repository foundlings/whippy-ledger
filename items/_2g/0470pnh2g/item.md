id: 0470pnh2g
kind: issue
title: Check repeated and redundant assignments
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: lqsnmvpr zqotqtyw
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnh2g` · Reviewed revision `0470pnjj5`

## Scope

Whippy has no checks for `almost_swapped`, `self_assignment`, `assign_op_pattern`, `misrefactored_assign_op`, `multi_assignments`, `manual_swap`, `temporary_assignment`, `redundant_locals`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `almost_swapped`, `self_assignment`, `assign_op_pattern`, `misrefactored_assign_op`, `multi_assignments`, `manual_swap`, `temporary_assignment`, `redundant_locals` using the pinned Clippy implementations as guidance. Adjacent statements and unambiguous plain bindings with primitive or equivalent place evidence. Include swaps, one-sided self assignments and two-step updates. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The assignments controls passed with original, edited and reversed scans, including suppression and escalation. All 8 checks have verified upstream decisions. The selected comparison found 79 primary sites with 12 misses. The ordinary replay matched 79 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`lqsnmvpr`](https://github.com/foundlings/whippy/commit/9cc0e9b764de), [`zqotqtyw`](https://github.com/foundlings/whippy/commit/cc7036ac5cdc).
