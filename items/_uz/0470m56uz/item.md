id: 0470m56uz
kind: issue
title: Check built-in output macro usage and empty formats
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: mntrpypo qkxzvrsw
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m56uz` · Reviewed revision `0470m58u9`

## Scope

Whippy misses 7 related Clippy checks on ordinary projects. `print_stdout`, `print_stderr`, `println_empty_string`, `writeln_empty_string`, `print_with_newline`, `write_with_newline`, `print_literal` are untracked by the current scanner.

Implement partial checks for `print_stdout`, `print_stderr`, `println_empty_string`, `writeln_empty_string`, `print_with_newline`, `write_with_newline`, `print_literal`. Use resolved built-in print macros with direct literal arguments. Include shadowed macros, escaped braces and actual versus escaped newlines. Exclude procedural macros. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Use resolved built-in print macros with direct literal arguments. Include shadowed macros, escaped braces and actual versus escaped newlines. Exclude procedural macros. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The print family matched all 7 registered names on pinned inputs, 84 primary matches and 1 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`mntrpypo`](https://github.com/foundlings/whippy/commit/7cd7b3a9b0dd), [`qkxzvrsw`](https://github.com/foundlings/whippy/commit/5bb184670666).
