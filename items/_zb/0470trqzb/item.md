id: 0470trqzb
kind: issue
title: Check redundant syntax and labels in ordinary Rust
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:18:29Z
evidence: yxqrxnpoornt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470trqzb` · Reviewed revision `0470trsx0`

## Scope

Whippy leaves the following rustc lints unregistered in the current coverage report. Projects using `unused_parens`, `unused_braces`, `unused_labels`, `unused_doc_comments`, `path_statements` have no corresponding diagnostics.

Add independent checks for `unused_parens`, `unused_braces`, `unused_labels`, `unused_doc_comments`, `path_statements` using the pinned rustc implementations as guidance. Use the compiler decisions for directly written expression contexts, unused loop labels, doc comments on statements and pure path statements. Check grammar-sensitive exceptions and preserve direct label uses. Cover directly written Rust under default settings. Exclude general macro expansion, automatic fixes, project compilation and exact parity. Document unproven cases.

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

[PR #269](https://github.com/foundlings/whippy/pull/269) · `python3 scripts/check-rust_unused.py`

The earlier build missed 6 original observations. Red `pwypkouw`. First implementation `xysmstrl`. Integrated check `rknvnsxp`.

All 5 built-ins have a matched occurrence in the shared control. The driver and standalone compiler comparisons differ by one expectation on a Clippy lint. Shared verification is tracked in [PR #272](https://github.com/foundlings/whippy/pull/272).
