id: 0470trqj0
kind: issue
title: Check fallback expressions and optional values
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trqj0` · Reviewed revision `0470trsrf`

## Scope

Whippy leaves the following Clippy lints unregistered in the current coverage report. Projects using `unnecessary_lazy_evaluations`, `unnecessary_map_or`, `obfuscated_if_else`, `option_as_ref_deref`, `expect_fun_call`, `unnecessary_option_map_or_else`, `unnecessary_result_map_or_else`, `manual_option_as_slice`, `manual_option_zip` have no corresponding diagnostics.

Add independent checks for `unnecessary_lazy_evaluations`, `unnecessary_map_or`, `obfuscated_if_else`, `option_as_ref_deref`, `expect_fun_call`, `unnecessary_option_map_or_else`, `unnecessary_result_map_or_else`, `manual_option_as_slice`, `manual_option_zip` using the pinned Clippy implementations as guidance. Check standard mapping, fallback and option methods with direct closures, stable literal or binding bodies and lazy versus eager effects. Exclude unknown callee identities. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

## Acceptance criteria

Inspect and record each upstream decision. For every check compare independent original positive and negative cases against the pinned Clippy driver, including exact primary starts, levels and multiplicity. Exercise suppression and escalation. Require complete served reports to match clean ones after an edit and reversal. Match at least one pinned UI site for each name. Preserve all prior selected matches without additional selected extras. Pass local and fresh public clone gates. Every check has a positive, a quiet negative, an upstream decision and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [ ] Inspect each pinned upstream decision and document exclusions.
- [ ] Commit the failing driver comparison before the implementation.
- [ ] Verify levels, primary sites, positive and negative cases, edits and reversal.
- [ ] Review the individual pull request with its issue, Qew ID and evidence.
- [ ] Land the reviewed changes and pass both local and fresh public gates.
- [ ] Record the passing evidence and verify Qew completion.
