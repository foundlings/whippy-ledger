id: 0470m56ah
kind: issue
title: Check written function signatures and generic constraints
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: koukprzm ptpkzows
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m56ah` · Reviewed revision `0470m58bv`

## Scope

Whippy misses 6 related Clippy checks on ordinary projects. `needless_arbitrary_self_type`, `multiple_bound_locations`, `extra_unused_lifetimes`, `redundant_static_lifetimes`, `needless_maybe_sized`, `type_repetition_in_bounds` are untracked by the current scanner.

Implement partial checks for `needless_arbitrary_self_type`, `multiple_bound_locations`, `extra_unused_lifetimes`, `redundant_static_lifetimes`, `needless_maybe_sized`, `type_repetition_in_bounds`. Include trait bounds, lifetime uses and omitted lifetimes, simple receivers, constants and distinct generic parameters. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include trait bounds, lifetime uses and omitted lifetimes, simple receivers, constants and distinct generic parameters. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The signatures family matched all 6 registered names on pinned inputs, 82 primary matches and 0 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`koukprzm`](https://github.com/foundlings/whippy/commit/f961dddafeb1), [`ptpkzows`](https://github.com/foundlings/whippy/commit/20331c7cfd20).
