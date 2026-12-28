id: 0470pnhpd
kind: issue
title: Check implicit ownership and reference conversions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:54:21Z
evidence: npmtukyw nvspmnsl orkyvxnk vonomyws qmuwtnwn
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470pnhpd` · Reviewed revision `0470pnk5t`

## Scope

Whippy has no checks for `implicit_clone`, `default_trait_access`, `deref_addrof`, `borrow_deref_ref`, `needless_borrowed_reference`, `explicit_auto_deref`, `unnecessary_to_owned`, `cloned_ref_to_slice_refs`. These gaps leave default or explicitly enabled diagnostics unobserved when replacing Clippy.

Add useful independent checks for `implicit_clone`, `default_trait_access`, `deref_addrof`, `borrow_deref_ref`, `needless_borrowed_reference`, `explicit_auto_deref`, `unnecessary_to_owned`, `cloned_ref_to_slice_refs` using the pinned Clippy implementations as guidance. Resolved Clone and Default uses, literal borrow and dereference pairs, reference patterns and owned conversions of common standard types. Cover directly written Rust with default configuration. Exclude automatic fixes, general macro expansion, project compilation and exact parity. Report unproven behavior.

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

The ownership controls passed with original, edited and reversed scans, including suppression and escalation. All 8 checks have verified upstream decisions. The selected comparison found 107 primary sites with 114 misses. The ordinary replay matched 107 sites across these checks. No selected extras or earlier losses.

Reviewed jj changes include [`npmtukyw`](https://github.com/foundlings/whippy/commit/b61181ce0d9c), [`nvspmnsl`](https://github.com/foundlings/whippy/commit/14e1f8d91bca), [`orkyvxnk`](https://github.com/foundlings/whippy/commit/d2b0700ee152), [`vonomyws`](https://github.com/foundlings/whippy/commit/aeb4126f4b0a), [`qmuwtnwn`](https://github.com/foundlings/whippy/commit/37c402cf3c20).
