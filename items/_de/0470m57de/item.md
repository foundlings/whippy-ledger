id: 0470m57de
kind: issue
title: Recognize direct literal unwrap and expect calls
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: quknkuzl yxxrroul
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m57de` · Reviewed revision `0470m59cy`

## Scope

Whippy misses 6 related Clippy checks on ordinary projects. `unnecessary_literal_unwrap`, `panicking_unwrap`, `option_env_unwrap`, `ok_expect`, `err_expect`, `unwrap_or_default` are untracked by the current scanner.

Implement partial checks for `unnecessary_literal_unwrap`, `panicking_unwrap`, `option_env_unwrap`, `ok_expect`, `err_expect`, `unwrap_or_default`. Use proof of standard types and methods. Include success and failure variants, custom names, shadowing and runtime unknowns. Exclude panicking fixes. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Use proof of standard types and methods. Include success and failure variants, custom names, shadowing and runtime unknowns. Exclude panicking fixes. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The unwraps family matched all 6 registered names on pinned inputs, 172 primary matches and 23 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`quknkuzl`](https://github.com/foundlings/whippy/commit/f1058164dcad), [`yxxrroul`](https://github.com/foundlings/whippy/commit/8d1394e15744).
