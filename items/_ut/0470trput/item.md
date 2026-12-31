id: 0470trput
kind: issue
title: Check numeric range and saturation idioms
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trput` · Reviewed revision `0470trrvg`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `min_max`, `inverted_saturating_sub`, `manual_clamp`, `manual_range_contains`, `manual_saturating_arithmetic`, `manual_abs_diff`, `manual_is_multiple_of`, `manual_rem_euclid`, `manual_div_ceil` have no corresponding diagnostics.

Add independent checks for `min_max`, `inverted_saturating_sub`, `manual_clamp`, `manual_range_contains`, `manual_saturating_arithmetic`, `manual_abs_diff`, `manual_is_multiple_of`, `manual_rem_euclid`, `manual_div_ceil` using the pinned Clippy implementations as guidance. Check written comparisons and standard integer method calls with stable operands and known signs. Use ordered boundaries and commuted forms where supported, with controls for mismatched operands. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #257](https://github.com/foundlings/whippy/pull/257) · `python3 scripts/check-range_math.py`

The earlier build missed 12 original observations. Red `yomoylwn`. First implementation `sylpmtnr`. Integrated check `rmmrzvsz`.

The selected native comparison matched 98 sites and missed 95 across these 9 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
