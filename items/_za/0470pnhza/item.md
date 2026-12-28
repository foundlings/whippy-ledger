id: 0470pnhza
kind: issue
title: Check literal formatting and assertions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: rrwuxlvu xqkyzpzo
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnhza` · Reviewed revision `0470pnk9d`

## Scope

Whippy has no checks for `write_literal`, `format_in_format_args`, `useless_format`, `useless_concat`, `unused_format_specs`, `bool_assert_comparison`, `assertions_on_constants`, `explicit_write`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `write_literal`, `format_in_format_args`, `useless_format`, `useless_concat`, `unused_format_specs`, `bool_assert_comparison`, `assertions_on_constants`, `explicit_write` using the pinned Clippy implementations as guidance. Standard print, write, formatting and assertion calls with parsed formats and explicit arguments. Include nested calls, constants, escaped braces and shadowed macros. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The `format_calls` controls passed with original, edited and reversed scans, including suppression and escalation. All 8 checks have verified upstream decisions. The selected comparison found 179 primary sites with 17 misses. The ordinary replay matched 179 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`rrwuxlvu`](https://github.com/foundlings/whippy/commit/4a09805bfe62), [`xqkyzpzo`](https://github.com/foundlings/whippy/commit/c78b96fa3fe0).
