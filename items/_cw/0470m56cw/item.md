id: 0470m56cw
kind: issue
title: Detect needless control transfers and discarded results
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: wzsqtvtn llxvkmww psmulqky vwtnkoxs
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m56cw` · Reviewed revision `0470m58gt`

## Scope

Whippy misses 6 related Clippy checks on ordinary projects. `needless_return`, `needless_continue`, `needless_question_mark`, `let_and_return`, `semicolon_inside_block`, `semicolon_outside_block` are untracked by the current scanner.

Implement partial checks for `needless_return`, `needless_continue`, `needless_question_mark`, `let_and_return`, `semicolon_inside_block`, `semicolon_outside_block`. Include closure and function boundaries, nested branches, trailing expressions and a negative with semantic side effects. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include closure and function boundaries, nested branches, trailing expressions and a negative with semantic side effects. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The returns family matched all 6 registered names on pinned inputs, 106 primary matches and 3 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`wzsqtvtn`](https://github.com/foundlings/whippy/commit/81de2056d789), [`llxvkmww`](https://github.com/foundlings/whippy/commit/8f01b8006af4), [`psmulqky`](https://github.com/foundlings/whippy/commit/d546bda24f39), [`vwtnkoxs`](https://github.com/foundlings/whippy/commit/f6c0b7c33433).
