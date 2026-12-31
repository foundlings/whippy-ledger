id: 0470trqs0
kind: issue
title: Check collection and field initialization patterns
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trqs0` · Reviewed revision `0470trsug`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `unnecessary_sort_by`, `map_entry`, `field_reassign_with_default`, `for_kv_map`, `iter_cloned_collect`, `manual_clear`, `manual_slice_fill`, `redundant_slicing`, `single_range_in_vec_init` have no corresponding diagnostics.

Add independent checks for `unnecessary_sort_by`, `map_entry`, `field_reassign_with_default`, `for_kv_map`, `iter_cloned_collect`, `manual_clear`, `manual_slice_fill`, `redundant_slicing`, `single_range_in_vec_init` using the pinned Clippy implementations as guidance. Check recognized standard maps, vectors and slice operations and simple first mutations of fresh local defaults. Exclude ambiguous receiver identity and unknown mutation order. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #267](https://github.com/foundlings/whippy/pull/267) · `python3 scripts/check-container_idioms.py`

The earlier build missed 10 original observations. Red `qyzzoqou`. First implementation `ywonwnxv`. Integrated check `vvnkoplq`.

The selected native comparison matched 32 sites and missed 67 across these 9 names. Both profiles retained earlier matches with zero extras. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
