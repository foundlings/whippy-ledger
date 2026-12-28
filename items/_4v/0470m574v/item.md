id: 0470m574v
kind: issue
title: Check directly written nested reference and collection types
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: vsukpkzr klmzmwzw
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m574v` · Reviewed revision `0470m5950`

## Scope

Whippy misses 7 related Clippy checks on ordinary projects. `option_option`, `ref_option_ref`, `borrowed_box`, `box_collection`, linkedlist, `vec_box`, `box_default` are untracked by the current scanner.

Implement partial checks for `option_option`, `ref_option_ref`, `borrowed_box`, `box_collection`, linkedlist, `vec_box`, `box_default`. Use resolved standard types. Include aliases, same-named custom types, valid references and conservative generic exclusions. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Use resolved standard types. Include aliases, same-named custom types, valid references and conservative generic exclusions. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The types family matched all 7 registered names on pinned inputs, 66 primary matches and 4 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`vsukpkzr`](https://github.com/foundlings/whippy/commit/15a081278c20), [`klmzmwzw`](https://github.com/foundlings/whippy/commit/f3615718260e).
