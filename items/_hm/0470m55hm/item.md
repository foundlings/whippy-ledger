id: 0470m55hm
kind: issue
title: Check explicit lint attributes and test annotations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: wnlonlyv wmzxrpvv
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m55hm` · Reviewed revision `0470m57ki`

## Scope

Whippy misses 8 related Clippy checks on ordinary projects. `allow_attributes`, `allow_attributes_without_reason`, `ignore_without_reason`, `should_panic_without_expect`, `inline_always`, `inline_fn_without_body`, `repr_packed_without_abi`, `deprecated_semver` are untracked by the current scanner.

Implement partial checks for `allow_attributes`, `allow_attributes_without_reason`, `ignore_without_reason`, `should_panic_without_expect`, `inline_always`, `inline_fn_without_body`, `repr_packed_without_abi`, `deprecated_semver`. Include reason strings, false lookalikes and nested attribute controls. Exclude generated `cfg_attr` contents. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include reason strings, false lookalikes and nested attribute controls. Exclude generated `cfg_attr` contents. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The attrs family matched all 8 registered names on pinned inputs, 18 primary matches and 1 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`wnlonlyv`](https://github.com/foundlings/whippy/commit/b3ed5001ba23), [`wmzxrpvv`](https://github.com/foundlings/whippy/commit/99601a1e74dc).
