id: 0470m56jz
kind: issue
title: Recognize simple loops and range patterns
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: qpxzktxo nzvklyyn
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m56jz` · Reviewed revision `0470m58mk`

## Scope

Whippy misses 6 related Clippy checks on ordinary projects. `manual_range_patterns`, `single_element_loop`, `almost_complete_range`, `reversed_empty_ranges`, `range_plus_one`, `range_minus_one` are untracked by the current scanner.

Implement partial checks for `manual_range_patterns`, `single_element_loop`, `almost_complete_range`, `reversed_empty_ranges`, `range_plus_one`, `range_minus_one`. Include inclusive and exclusive endpoints, gaps, nested loops and nonliteral bounds. Exclude custom iterator semantics. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include inclusive and exclusive endpoints, gaps, nested loops and nonliteral bounds. Exclude custom iterator semantics. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The ranges family matched all 6 registered names on pinned inputs, 58 primary matches and 27 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`qpxzktxo`](https://github.com/foundlings/whippy/commit/6a356bf66ce6), [`nzvklyyn`](https://github.com/foundlings/whippy/commit/3f7c6f6c196f).
