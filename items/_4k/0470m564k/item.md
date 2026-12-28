id: 0470m564k
kind: issue
title: Detect source-level item placement and declaration issues
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: rvnmpqlr tzuztmpp
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m564k` · Reviewed revision `0470m585j`

## Scope

Whippy misses 7 related Clippy checks on ordinary projects. `items_after_statements`, `items_after_test_module`, `manual_non_exhaustive`, `partialeq_ne_impl`, `struct_excessive_bools`, `init_numbered_fields`, `trailing_empty_array` are untracked by the current scanner.

Implement partial checks for `items_after_statements`, `items_after_test_module`, `manual_non_exhaustive`, `partialeq_ne_impl`, `struct_excessive_bools`, `init_numbered_fields`, `trailing_empty_array`. Include private and public contexts, test module placement and named versus tuple fields. Exclude conditional expansion and configured thresholds. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include private and public contexts, test module placement and named versus tuple fields. Exclude conditional expansion and configured thresholds. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The items family matched all 7 registered names on pinned inputs, 25 primary matches and 3 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`rvnmpqlr`](https://github.com/foundlings/whippy/commit/a74320798a1b), [`tzuztmpp`](https://github.com/foundlings/whippy/commit/eb822b94d02c).
