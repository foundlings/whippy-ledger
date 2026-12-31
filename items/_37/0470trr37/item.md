id: 0470trr37
kind: issue
title: Check reachability and redundant bindings
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trr37` · Reviewed revision `0470trt2g`

## Scope

Whippy leaves the following rustc lints unregistered in the current coverage report. Projects using `unreachable_code`, `unused_mut`, `irrefutable_let_patterns`, `unused_comparisons`, `for_loops_over_fallibles` have no corresponding diagnostics.

Add independent checks for `unreachable_code`, `unused_mut`, `irrefutable_let_patterns`, `unused_comparisons`, `for_loops_over_fallibles` using the pinned rustc implementations as guidance. Use compiler decisions on direct exits, visibly unmutated simple local values, irrefutable patterns, integer range comparisons and standard Option or Result loops. Exclude indirect mutation and generated control flow. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

## Acceptance criteria

Inspect and record each upstream decision. For every check compare independent original positive and negative cases against the pinned rustc and Clippy drivers, including exact primary starts, levels and multiplicity. Exercise suppression and escalation. Require complete served reports to match clean ones after an edit and reversal. Preserve prior built-in controls. Preserve all prior selected matches without additional selected extras. Pass local and fresh public clone gates. Every check has a positive, a quiet negative, an upstream decision and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Inspect each pinned upstream decision and document exclusions.
- [x] Commit the failing driver comparison before the implementation.
- [x] Verify levels, primary sites, positive and negative cases, edits and reversal.
- [x] Review the individual pull request with its issue, Qew ID and evidence.
- [ ] Land the reviewed changes and pass both local and fresh public gates.
- [ ] Record the passing evidence and verify Qew completion.

## Verification

[PR #271](https://github.com/foundlings/whippy/pull/271) · `python3 scripts/check-rust_flow.py`

The earlier build missed 6 original observations. Red `yrxlrnkz`. First implementation `wwqptlqq`. Integrated check `xsmvtuwp`.

All 5 built-ins have a matched occurrence in the shared control. The driver and standalone compiler comparisons differ by one expectation on a Clippy lint. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
