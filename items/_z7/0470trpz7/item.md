id: 0470trpz7
kind: issue
title: Check string pattern and comparison idioms
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trpz7` · Reviewed revision `0470trs26`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `suspicious_splitn`, `match_str_case_mismatch`, `manual_ignore_case_cmp`, `manual_is_ascii_check`, `manual_split_once`, `needless_splitn`, `collapsible_str_replace`, `chars_last_cmp`, `chars_next_cmp` have no corresponding diagnostics.

Add independent checks for `suspicious_splitn`, `match_str_case_mismatch`, `manual_ignore_case_cmp`, `manual_is_ascii_check`, `manual_split_once`, `needless_splitn`, `collapsible_str_replace`, `chars_last_cmp`, `chars_next_cmp` using the pinned Clippy implementations as guidance. Resolve written standard strings, case and character comparisons, consecutive replacements, bounded splits and direct match scrutinees. Keep custom methods and byte/Unicode distinctions in the controls. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #259](https://github.com/foundlings/whippy/pull/259) · `python3 scripts/check-text_patterns.py`

The earlier build missed 12 original observations. Red `llqmysok`, `ympqtryz`. First implementation `wposnlwt`. Integrated check `kslnzury`.

The selected native comparison matched 101 sites and missed 60 across these 9 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
