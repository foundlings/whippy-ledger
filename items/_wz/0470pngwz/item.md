id: 0470pngwz
kind: issue
title: Check control flow and unit-returning blocks
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: ktolxkzt npzysmym
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pngwz` · Reviewed revision `0470pnjfy`

## Scope

Whippy has no checks for `semicolon_if_nothing_returned`, `if_same_then_else`, `ifs_same_cond`, `never_loop`, `single_match`, `single_match_else`, `collapsible_match`, `needless_match`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `semicolon_if_nothing_returned`, `if_same_then_else`, `ifs_same_cond`, `never_loop`, `single_match`, `single_match_else`, `collapsible_match`, `needless_match` using the pinned Clippy implementations as guidance. Straightforward returning blocks, unit-valued tails, repeated conditions, one-use matches and branches with no back edge. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The `control_flow` controls passed with original, edited and reversed scans, including suppression and escalation. All 8 checks have verified upstream decisions. The selected comparison found 81 primary sites with 63 misses. The ordinary replay matched 81 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`ktolxkzt`](https://github.com/foundlings/whippy/commit/0cf9fb8adaa6), [`npzysmym`](https://github.com/foundlings/whippy/commit/0d07c6aef036).
