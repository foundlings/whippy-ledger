id: 0470m55ts
kind: issue
title: Check binding names, parameters and explicit placeholders
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: syqlvqvr ywtoxxmn
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m55ts` · Reviewed revision `0470m57xm`

## Scope

Whippy misses 6 related Clippy checks on ordinary projects. `just_underscores_and_digits`, `duplicate_underscore_argument`, `let_with_type_underscore`, `disallowed_names`, `many_single_char_names`, `redundant_pattern` are untracked by the current scanner.

Implement partial checks for `just_underscores_and_digits`, `duplicate_underscore_argument`, `let_with_type_underscore`, `disallowed_names`, `many_single_char_names`, `redundant_pattern`. Distinguish bindings from paths and fields, nested function boundaries, allowed underscores and the default name set. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Distinguish bindings from paths and fields, nested function boundaries, allowed underscores and the default name set. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The bindings family matched all 6 registered names on pinned inputs, 38 primary matches and 0 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`syqlvqvr`](https://github.com/foundlings/whippy/commit/4247b45d8eeb), [`ywtoxxmn`](https://github.com/foundlings/whippy/commit/dee335520d40).
