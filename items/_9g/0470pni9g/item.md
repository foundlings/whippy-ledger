id: 0470pni9g
kind: issue
title: Simplify pattern matching and destructuring
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: pksqlolw snpttrtp rlznztyw
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pni9g` · Reviewed revision `0470pnkif`

## Scope

Whippy has no checks for `unnested_or_patterns`, `wildcard_in_or_patterns`, `unneeded_wildcard_pattern`, `match_like_matches_macro`, `match_as_ref`, `match_result_ok`, `manual_let_else`, `redundant_pattern_matching`, `toplevel_ref_arg`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `unnested_or_patterns`, `wildcard_in_or_patterns`, `unneeded_wildcard_pattern`, `match_like_matches_macro`, `match_as_ref`, `match_result_ok`, `manual_let_else`, `redundant_pattern_matching`, `toplevel_ref_arg` using the pinned Clippy implementations as guidance. Explicit match arms and patterns, direct standard variants, simple option mapping, guards and let expressions. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The matching controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 253 primary sites with 42 misses. The ordinary replay matched 253 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`pksqlolw`](https://github.com/foundlings/whippy/commit/a36f336ed7be), [`snpttrtp`](https://github.com/foundlings/whippy/commit/93c782d24919), [`rlznztyw`](https://github.com/foundlings/whippy/commit/b7c5da23e987).
