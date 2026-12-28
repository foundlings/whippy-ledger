id: 0470trr37
kind: issue
title: Check reachability and redundant bindings
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trr37` · Reviewed revision `0470trt2g`

## Scope

Whippy leaves the following rustc lints unregistered in the current coverage report. Projects using `unreachable_code`, `unused_mut`, `irrefutable_let_patterns`, `unused_comparisons`, `for_loops_over_fallibles` have no corresponding diagnostics.

Add independent checks for `unreachable_code`, `unused_mut`, `irrefutable_let_patterns`, `unused_comparisons`, `for_loops_over_fallibles` using the pinned rustc implementations as guidance. Use compiler decisions on direct exits, visibly unmutated simple local values, irrefutable patterns, integer range comparisons and standard Option or Result loops. Exclude indirect mutation and generated control flow. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

## Acceptance criteria

Inspect and record each upstream decision. For every check compare independent original positive and negative cases against the pinned rustc and Clippy drivers, including exact primary starts, levels and multiplicity. Exercise suppression and escalation. Require complete served reports to match clean ones after an edit and reversal. Preserve prior built-in controls. Preserve all prior selected matches without additional selected extras. Pass local and fresh public clone gates. Every check has a positive, a quiet negative, an upstream decision and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [ ] Inspect each pinned upstream decision and document exclusions.
- [ ] Commit the failing driver comparison before the implementation.
- [ ] Verify levels, primary sites, positive and negative cases, edits and reversal.
- [ ] Review the individual pull request with its issue, Qew ID and evidence.
- [ ] Land the reviewed changes and pass both local and fresh public gates.
- [ ] Record the passing evidence and verify Qew completion.
