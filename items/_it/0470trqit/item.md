id: 0470trqit
kind: issue
title: Check Option and Result control flow
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trqit` · Reviewed revision `0470trsiw`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `question_mark`, `unnecessary_unwrap`, `manual_map`, `manual_filter`, `manual_unwrap_or`, `manual_unwrap_or_default`, `manual_ok_err`, `unnecessary_unwrap_unchecked`, `manual_ok_or` have no corresponding diagnostics.

Add independent checks for `question_mark`, `unnecessary_unwrap`, `manual_map`, `manual_filter`, `manual_unwrap_or`, `manual_unwrap_or_default`, `manual_ok_err`, `unnecessary_unwrap_unchecked`, `manual_ok_or` using the pinned Clippy implementations as guidance. Resolve discriminants and directly written branches on the same binding. Respect ownership, early return, diverging paths and variant identities. Include nonstandard types among negatives. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #264](https://github.com/foundlings/whippy/pull/264) · `python3 scripts/check-maybe_flow.py`

The earlier build missed 11 original observations. Red `pyrklpst`, `xuprksnn`, `tpmokxrx`. First implementation `knpuztss`. Integrated check `vzksqonz`.

The selected native comparison matched 46 sites and missed 157 across these 9 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
