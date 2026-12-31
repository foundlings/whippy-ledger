id: 0470trq6f
kind: issue
title: Check loop progress and useless expressions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trq6f` · Reviewed revision `0470trs85`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `while_immutable_condition`, `no_effect`, `unnecessary_operation`, `needless_late_init`, `diverging_sub_expression`, `short_circuit_statement`, `while_let_loop`, `redundant_closure_call` have no corresponding diagnostics.

Add independent checks for `while_immutable_condition`, `no_effect`, `unnecessary_operation`, `needless_late_init`, `diverging_sub_expression`, `short_circuit_statement`, `while_let_loop`, `redundant_closure_call` using the pinned Clippy implementations as guidance. Cover ordinary local predicates with explicit mutation evidence, written blocks, empty effects, adjacent declaration and assignment and callable closures. Reject uncertain side effects. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

## Acceptance criteria

Inspect and record each upstream decision. For every check compare independent original positive and negative cases against the pinned Clippy driver, including exact primary starts, levels and multiplicity. Exercise suppression and escalation. Require complete served reports to match clean ones after an edit and reversal. Match at least one pinned UI site for each name. Preserve all prior selected matches without additional selected extras. Pass local and fresh public clone gates. Every check has a positive, a quiet negative, an upstream decision and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Inspect each pinned upstream decision and document exclusions.
- [x] Commit the failing driver comparison before the implementation.
- [x] Verify levels, primary sites, positive and negative cases, edits and reversal.
- [x] Review the individual pull request with its issue, Qew ID and evidence.
- [ ] Land the reviewed changes and pass both local and fresh public gates.
- [ ] Record the passing evidence and verify Qew completion.

## Verification

[PR #261](https://github.com/foundlings/whippy/pull/261) · `python3 scripts/check-control_paths.py`

The earlier build missed 10 original observations. Red `pupoyllm`. First implementation `kymnmxnk`. Integrated check `nuxtsywp`.

The selected native comparison matched 99 sites and missed 27 across these 8 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
