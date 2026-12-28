id: 0470m570u
kind: issue
title: Detect redundant primitive boolean expressions and comparisons
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: srqvmlrs zlyorsum
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m570u` · Reviewed revision `0470m590j`

## Scope

Whippy misses 5 related Clippy checks on ordinary projects. `bool_comparison`, `double_comparisons`, `needless_bitwise_bool`, `overly_complex_bool_expr`, `nonminimal_bool` are untracked by the current scanner.

Implement partial checks for `bool_comparison`, `double_comparisons`, `needless_bitwise_bool`, `overly_complex_bool_expr`, `nonminimal_bool`. Use known bool operands and exclude side effects. Include negation, identity transformations, short-circuiting, custom operator and mutated operand controls. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Use known bool operands and exclude side effects. Include negation, identity transformations, short-circuiting, custom operator and mutated operand controls. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The bools family matched all 5 registered names on pinned inputs, 68 primary matches and 54 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`srqvmlrs`](https://github.com/foundlings/whippy/commit/bddc02916db7), [`zlyorsum`](https://github.com/foundlings/whippy/commit/e92368527545).
