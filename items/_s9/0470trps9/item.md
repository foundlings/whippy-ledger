id: 0470trps9
kind: issue
title: Check raw pointers and exposed references
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trps9` · Reviewed revision `0470trrtz`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `not_unsafe_ptr_arg_deref`, `mut_from_ref`, `nonnull_unchecked_on_box_ptr`, `manual_dangling_ptr`, `from_raw_with_void_ptr`, `fn_to_numeric_cast`, `fn_to_numeric_cast_with_truncation`, `cast_enum_constructor` have no corresponding diagnostics.

Add independent checks for `not_unsafe_ptr_arg_deref`, `mut_from_ref`, `nonnull_unchecked_on_box_ptr`, `manual_dangling_ptr`, `from_raw_with_void_ptr`, `fn_to_numeric_cast`, `fn_to_numeric_cast_with_truncation`, `cast_enum_constructor` using the pinned Clippy implementations as guidance. Check directly written pointer parameters and dereferences, concrete returned references with named lifetimes, standard allocation and conversion calls and known function items. Exclude indirect alias analysis. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #255](https://github.com/foundlings/whippy/pull/255) · `python3 scripts/check-raw_api.py`

The earlier build missed 8 original observations. Red `tnxytwty`. First implementation `nqkzxnml`. Integrated check `uuwmxyww`.

The selected native comparison matched 40 sites and missed 38 across these 8 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
