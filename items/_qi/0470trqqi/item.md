id: 0470trqqi
kind: issue
title: Check bounds, exported results and allocations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trqqi` · Reviewed revision `0470trssq`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `redundant_allocation`, `borrow_interior_mutable_const`, `declare_interior_mutable_const`, `implied_bounds_in_impls`, `result_large_err`, `mutable_key_type`, `result_unit_err`, `extra_unused_type_parameters` have no corresponding diagnostics.

Add independent checks for `redundant_allocation`, `borrow_interior_mutable_const`, `declare_interior_mutable_const`, `implied_bounds_in_impls`, `result_large_err`, `mutable_key_type`, `result_unit_err`, `extra_unused_type_parameters` using the pinned Clippy implementations as guidance. Check written bounds, standard container and interior mutability types, direct const references and concrete Result signatures with measured error layout. Include custom shadows and unknown layouts. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #266](https://github.com/foundlings/whippy/pull/266) · `python3 scripts/check-api_types.py`

The earlier build missed 9 original observations. Red `nmwumspq`, `wprkpvrl`. First implementation `lnrvxvoo`. Integrated check `pyzylskl`.

The selected native comparison matched 85 sites and missed 82 across these 8 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
