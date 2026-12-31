id: 0470trquj
kind: issue
title: Check built-in naming conventions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trquj` · Reviewed revision `0470trsvt`

## Scope

Whippy leaves the following rustc lints unregistered in the current coverage report. Projects using `non_snake_case`, `non_camel_case_types`, `non_upper_case_globals`, `non_shorthand_field_patterns` have no corresponding diagnostics.

Add independent checks for `non_snake_case`, `non_camel_case_types`, `non_upper_case_globals`, `non_shorthand_field_patterns` using the pinned rustc implementations as guidance. Use the compiler implementation for ordinary declared names, fields, bindings, pattern shorthands and self aliases. Cover snake, camel and constant casing exceptions. Skip ambiguous macro-generated or externally named definitions. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

## Acceptance criteria

Inspect and record each upstream decision. For every check compare independent original positive and negative cases against the pinned rustc and Clippy drivers, including exact primary starts, levels and multiplicity. Exercise suppression and escalation. Require complete served reports to match clean ones after an edit and reversal. Preserve prior built-in controls. Preserve all prior selected matches without additional selected extras. Pass local and fresh public clone gates. Every check has a positive, a quiet negative, an upstream decision and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Inspect each pinned upstream decision and document exclusions.
- [x] Commit the failing driver comparison before the implementation.
- [x] Verify levels, primary sites, positive and negative cases, edits and reversal.
- [x] Review the individual pull request with its issue, Qew ID and evidence.
- [ ] Land the reviewed changes and pass both local and fresh public gates.
- [ ] Record the passing evidence and verify Qew completion.

## Verification

[PR #268](https://github.com/foundlings/whippy/pull/268) · `python3 scripts/check-rust_names.py`

The earlier build missed 12 original observations. Red `pqmmkomo`. First implementation `vtsrmlnl`. Integrated check `skkwuoms`.

All 4 built-ins have a matched occurrence in the shared control. The driver and standalone compiler comparisons differ by one expectation on a Clippy lint. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
