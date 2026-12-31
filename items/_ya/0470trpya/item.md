id: 0470trpya
kind: issue
title: Check numeric conversions and bit count idioms
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trpya` · Reviewed revision `0470trs0c`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `enum_clike_unportable_variant`, `mismatched_bit_width_type`, `unnecessary_cast`, `needless_nonzero_get`, `manual_bits`, `legacy_numeric_constants`, `cast_abs_to_unsigned`, from_str_radix_10, `unnecessary_fallible_conversions` have no corresponding diagnostics.

Add independent checks for `enum_clike_unportable_variant`, `mismatched_bit_width_type`, `unnecessary_cast`, `needless_nonzero_get`, `manual_bits`, `legacy_numeric_constants`, `cast_abs_to_unsigned`, from_str_radix_10, `unnecessary_fallible_conversions` using the pinned Clippy implementations as guidance. Resolve primitive cast widths, known discriminants, unit scale and numeric APIs. Check suffix-sensitive casts and renamed primitive operations without suggesting edits. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #258](https://github.com/foundlings/whippy/pull/258) · `python3 scripts/check-number_types.py`

The earlier build missed 10 original observations. Red `mvkkmykq`. First implementation `sxsxzxts`. Integrated check `qoluputz`.

The selected native comparison matched 126 sites and missed 126 across these 9 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
