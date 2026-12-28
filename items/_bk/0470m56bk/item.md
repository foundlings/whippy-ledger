id: 0470m56bk
kind: issue
title: Check signed and unsigned arithmetic with literal operands
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: wruzlppx pooplrus qvptslvy vrzmztsy
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m56bk` · Reviewed revision `0470m58g5`

## Scope

Whippy misses 7 related Clippy checks on ordinary projects. `modulo_one`, `zero_divided_by_zero`, `int_plus_one`, precedence, `precedence_bits`, `decimal_bitwise_operands`, `needless_parens_on_range_literals` are untracked by the current scanner.

Implement partial checks for `modulo_one`, `zero_divided_by_zero`, `int_plus_one`, precedence, `precedence_bits`, `decimal_bitwise_operands`, `needless_parens_on_range_literals`. Include operator precedence, parenthesized alternatives, zero and negative one, and runtime operands. Ensure primitive-only cases cannot trigger on overloaded operators. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include operator precedence, parenthesized alternatives, zero and negative one, and runtime operands. Ensure primitive-only cases cannot trigger on overloaded operators. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The arithmetic family matched all 7 registered names on pinned inputs, 68 primary matches and 0 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`wruzlppx`](https://github.com/foundlings/whippy/commit/f11f619537b3), [`pooplrus`](https://github.com/foundlings/whippy/commit/ac4541299dc0), [`qvptslvy`](https://github.com/foundlings/whippy/commit/44ac157ee0b9), [`vrzmztsy`](https://github.com/foundlings/whippy/commit/4497b92ba705).
