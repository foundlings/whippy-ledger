id: 0470trquj
kind: issue
title: Check built-in naming conventions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trquj` · Reviewed revision `0470trsvt`

## Scope

Whippy leaves the following rustc lints unregistered in the current coverage report. Projects using `non_snake_case`, `non_camel_case_types`, `non_upper_case_globals`, `non_shorthand_field_patterns` have no corresponding diagnostics.

Add independent checks for `non_snake_case`, `non_camel_case_types`, `non_upper_case_globals`, `non_shorthand_field_patterns` using the pinned rustc implementations as guidance. Use the compiler implementation for ordinary declared names, fields, bindings, pattern shorthands and self aliases. Cover snake, camel and constant casing exceptions. Skip ambiguous macro-generated or externally named definitions. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

## Acceptance criteria

Inspect and record each upstream decision. For every check compare independent original positive and negative cases against the pinned rustc and Clippy drivers, including exact primary starts, levels and multiplicity. Exercise suppression and escalation. Require complete served reports to match clean ones after an edit and reversal. Preserve prior built-in controls. Preserve all prior selected matches without additional selected extras. Pass local and fresh public clone gates. Every check has a positive, a quiet negative, an upstream decision and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [ ] Inspect each pinned upstream decision and document exclusions.
- [ ] Commit the failing driver comparison before the implementation.
- [ ] Verify levels, primary sites, positive and negative cases, edits and reversal.
- [ ] Review the individual pull request with its issue, Qew ID and evidence.
- [ ] Land the reviewed changes and pass both local and fresh public gates.
- [ ] Record the passing evidence and verify Qew completion.
