id: 0470pni0p
kind: issue
title: Check file handling and I/O usage
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: lmqypotr smlmwqxx
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pni0p` · Reviewed revision `0470pnkc8`

## Scope

Whippy has no checks for `nonsensical_open_options`, `ineffective_open_options`, `suspicious_open_options`, `non_octal_unix_permissions`, `permissions_set_readonly_false`, `unused_io_amount`, `seek_from_current`, `seek_to_start_instead_of_rewind`, `unbuffered_bytes`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `nonsensical_open_options`, `ineffective_open_options`, `suspicious_open_options`, `non_octal_unix_permissions`, `permissions_set_readonly_false`, `unused_io_amount`, `seek_from_current`, `seek_to_start_instead_of_rewind`, `unbuffered_bytes` using the pinned Clippy implementations as guidance. Standard filesystem and I/O methods, direct builder chains and known integer mode arguments. Include custom builders and ignored or consumed byte counts. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The `file_options` controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 45 primary sites with 7 misses. The ordinary replay matched 45 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`lmqypotr`](https://github.com/foundlings/whippy/commit/283fa0e672df), [`smlmwqxx`](https://github.com/foundlings/whippy/commit/fa0583827b4e).
