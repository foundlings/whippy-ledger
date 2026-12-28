id: 0470m55sm
kind: issue
title: Detect redundant visibility, import and module forms
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: xqollzrk sxtxrmnu
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m55sm` · Reviewed revision `0470m57qt`

## Scope

Whippy misses 7 related Clippy checks on ordinary projects. `needless_pub_self`, `pub_with_shorthand`, `pub_without_shorthand`, `single_component_path_imports`, `unnecessary_self_imports`, `module_inception`, `pub_use` are untracked by the current scanner.

Implement partial checks for `needless_pub_self`, `pub_with_shorthand`, `pub_without_shorthand`, `single_component_path_imports`, `unnecessary_self_imports`, `module_inception`, `pub_use`. Include grouped imports, aliases, visibility spelled with in, a nested module and distinct sibling names. No speculative cross-file resolution. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include grouped imports, aliases, visibility spelled with in, a nested module and distinct sibling names. No speculative cross-file resolution. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The visibility family matched all 7 registered names on pinned inputs, 26 primary matches and 0 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`xqollzrk`](https://github.com/foundlings/whippy/commit/2f6e5032e2f6), [`sxtxrmnu`](https://github.com/foundlings/whippy/commit/659c0d107fd9).
