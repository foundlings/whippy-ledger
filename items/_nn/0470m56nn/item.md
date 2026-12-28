id: 0470m56nn
kind: issue
title: Recognize approximate standard numeric constants and float spelling
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: tlvlpyvu ytwwskyq lowutqpo qywxlxqw xvovlvyp
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m56nn` · Reviewed revision `0470m58so`

## Scope

Whippy misses 4 related Clippy checks on ordinary projects. `approx_constant`, `excessive_precision`, `lossy_float_literal`, `float_equality_without_abs` are untracked by the current scanner.

Implement partial checks for `approx_constant`, `excessive_precision`, `lossy_float_literal`, `float_equality_without_abs`. Cover multiple standard constants with explicit single and double precision, negative controls sharing a short prefix, and at least one precision boundary. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Cover multiple standard constants with explicit single and double precision, negative controls sharing a short prefix, and at least one precision boundary. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The floating family matched all 4 registered names on pinned inputs, 77 primary matches and 3 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`tlvlpyvu`](https://github.com/foundlings/whippy/commit/f583dfa33b66), [`ytwwskyq`](https://github.com/foundlings/whippy/commit/d67a30114eac), [`lowutqpo`](https://github.com/foundlings/whippy/commit/3cc2290527af), [`qywxlxqw`](https://github.com/foundlings/whippy/commit/a5c714b3a148), [`xvovlvyp`](https://github.com/foundlings/whippy/commit/9374f5123737).
