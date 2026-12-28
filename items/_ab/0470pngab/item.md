id: 0470pngab
kind: issue
title: Check public documentation contracts
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: yrktqzxx uoklpnrk
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pngab` · Reviewed revision `0470pnik6`

## Scope

Whippy has no checks for `missing_errors_doc`, `missing_panics_doc`, `missing_safety_doc`, `unnecessary_safety_doc`, `suspicious_doc_comments`, `tabs_in_doc_comments`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `missing_errors_doc`, `missing_panics_doc`, `missing_safety_doc`, `unnecessary_safety_doc`, `suspicious_doc_comments`, `tabs_in_doc_comments` using the pinned Clippy implementations as guidance. Public Result functions, unsafe items, direct panic paths, headings, comments and indented code. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

## Acceptance criteria

Inspect and record the upstream decision for each name. For every check compare at least one positive and one negative original case against the pinned driver, with exact lint, primary start, multiplicity and level. Include suppression and escalation, and compare complete served reports with clean through an edit and reversal. Select a pinned UI reference for every name. Preserve all prior selected matches without additional selected extras. Run the local and fresh public clone gates. Every check has a real positive, a quiet negative and a documented coverage boundary. All specified comparisons and gates pass.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The `doc_sections` controls passed with original, edited and reversed scans, including suppression and escalation. All 6 checks have verified upstream decisions. The selected comparison found 63 primary sites with 2 misses. The ordinary replay matched 63 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`yrktqzxx`](https://github.com/foundlings/whippy/commit/577188a1d8a8), [`uoklpnrk`](https://github.com/foundlings/whippy/commit/3466173ef022).
