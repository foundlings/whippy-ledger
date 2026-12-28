id: 0470pnhxk
kind: issue
title: Check redundant string operations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: wotuktlz snluzokn xrkspoxx
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnhxk` · Reviewed revision `0470pnk94`

## Scope

Whippy has no checks for `needless_as_bytes`, `redundant_as_str`, `single_char_add_str`, `string_extend_chars`, string_from_utf8_as_bytes, `sliced_string_as_bytes`, `trim_split_whitespace`, `repeat_once`, `manual_str_repeat`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `needless_as_bytes`, `redundant_as_str`, `single_char_add_str`, `string_extend_chars`, string_from_utf8_as_bytes, `sliced_string_as_bytes`, `trim_split_whitespace`, `repeat_once`, `manual_str_repeat` using the pinned Clippy implementations as guidance. Resolved standard str and String methods on literal, parameter and local receivers. Cover UTF-8, sliced strings and same-spelling custom methods. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The `string_calls` controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 57 primary sites with 6 misses. The ordinary replay matched 57 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`wotuktlz`](https://github.com/foundlings/whippy/commit/3db0bda714fc), [`snluzokn`](https://github.com/foundlings/whippy/commit/1c11288ffdd2), [`xrkspoxx`](https://github.com/foundlings/whippy/commit/3d1e55cbdb89).
