id: 0470trq3e
kind: issue
title: Check formatting calls and implementations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trq3e` · Reviewed revision `0470trs2t`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `recursive_format_impl`, `inherent_to_string_shadow_display`, `print_in_format_impl`, `inherent_to_string`, `useless_borrows_in_formatting`, `to_string_in_format_args`, `uninlined_format_args` have no corresponding diagnostics.

Add independent checks for `recursive_format_impl`, `inherent_to_string_shadow_display`, `print_in_format_impl`, `inherent_to_string`, `useless_borrows_in_formatting`, `to_string_in_format_args`, `uninlined_format_args` using the pinned Clippy implementations as guidance. Check named standard formatting methods and direct macro invocations, simple format fields and inherent methods on types with proven trait implementations. Preserve shadow and alias boundaries. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #260](https://github.com/foundlings/whippy/pull/260) · `python3 scripts/check-format-impls.py`

The earlier build missed 14 original observations. Red `uqrqxxrk`. First implementation `krzxyrmt`. Integrated check `stmmsutu`.

The selected native comparison matched 151 sites and missed 13 across these 7 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
