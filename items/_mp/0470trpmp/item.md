id: 0470trpmp
kind: issue
title: Check initialization and replacement idioms
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trpmp` · Reviewed revision `0470trrnt`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `uninit_vec`, `mem_replace_with_uninit`, `uninit_assumed_init`, `mem_replace_with_default`, `mem_replace_option_with_none`, `mem_replace_option_with_some`, `replace_box`, `manual_take` have no corresponding diagnostics.

Add independent checks for `uninit_vec`, `mem_replace_with_uninit`, `uninit_assumed_init`, `mem_replace_with_default`, `mem_replace_option_with_none`, `mem_replace_option_with_some`, `replace_box`, `manual_take` using the pinned Clippy implementations as guidance. Resolve Vec and MaybeUninit along with standard mem::replace and Option calls. Cover direct expressions and adjacent same-binding length changes. Exclude arbitrary data flow through calls. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #254](https://github.com/foundlings/whippy/pull/254) · `python3 scripts/check-memory_init.py`

The earlier build missed 9 original observations. Red `vmttpyxk`. First implementation `ruxquowz`. Integrated check `ruvlzoqy`.

The selected native comparison matched 62 sites and missed 22 across these 8 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
