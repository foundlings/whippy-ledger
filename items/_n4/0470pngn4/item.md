id: 0470pngn4
kind: issue
title: Measure nested types and long functions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: kovztlrw vomrusrs sokunsvk
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pngn4` · Reviewed revision `0470pniy8`

## Scope

Whippy has no checks for `too_many_lines`, `type_complexity`, `cognitive_complexity`, `large_const_arrays`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `too_many_lines`, `type_complexity`, `cognitive_complexity`, `large_const_arrays` using the pinned Clippy implementations as guidance. Score explicit nested types and suppress nested collection checks where upstream does. Count ordinary function bodies, control flow and fixed arrays with known element size. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The complexity controls passed with original, edited and reversed scans, including suppression and escalation. All 4 checks have verified upstream decisions. The selected comparison found 53 primary sites with 2 misses. The ordinary replay matched 53 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`kovztlrw`](https://github.com/foundlings/whippy/commit/b81514383a31), [`vomrusrs`](https://github.com/foundlings/whippy/commit/5448d7c36987), [`sokunsvk`](https://github.com/foundlings/whippy/commit/90f6c9fc7afc).
