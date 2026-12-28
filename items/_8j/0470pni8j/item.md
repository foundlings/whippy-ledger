id: 0470pni8j
kind: issue
title: Detect suspect pointer casts and arithmetic
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: qpooyylw xpnuyrkl lspqwyrx uuyoozwr
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pni8j` · Reviewed revision `0470pnkhv`

## Scope

Whippy has no checks for `cmp_null`, `zero_ptr`, `ptr_eq`, `ptr_offset_with_cast`, `zst_offset`, `cast_slice_from_raw_parts`, `size_of_ref`, `size_of_in_element_count`, `crosspointer_transmute`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `cmp_null`, `zero_ptr`, `ptr_eq`, `ptr_offset_with_cast`, `zst_offset`, `cast_slice_from_raw_parts`, `size_of_ref`, `size_of_in_element_count`, `crosspointer_transmute` using the pinned Clippy implementations as guidance. Static raw-pointer and reference comparisons, direct casts, known zero-size or size-of operands and qualified standard functions. No execution of pointer operations. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The pointers controls passed with original, edited and reversed scans, including suppression and escalation. All 9 checks have verified upstream decisions. The selected comparison found 94 primary sites with 1 misses. The ordinary replay matched 94 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`qpooyylw`](https://github.com/foundlings/whippy/commit/0064eceee861), [`xpnuyrkl`](https://github.com/foundlings/whippy/commit/23e18974385e), [`lspqwyrx`](https://github.com/foundlings/whippy/commit/f0b4dfc50c81), [`uuyoozwr`](https://github.com/foundlings/whippy/commit/dbab7b5df5da).
