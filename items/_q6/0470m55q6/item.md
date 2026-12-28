id: 0470m55q6
kind: issue
title: Check written configuration and attribute syntax
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: plrpzpyw qonqqlvw
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m55q6` · Reviewed revision `0470m57pn`

## Scope

Whippy misses 6 related Clippy checks on ordinary projects. `non_minimal_cfg`, `deprecated_cfg_attr`, `deprecated_clippy_cfg_attr`, `duplicated_attributes`, `mixed_attributes_style`, `no_mangle_with_rust_abi` are untracked by the current scanner.

Implement partial checks for `non_minimal_cfg`, `deprecated_cfg_attr`, `deprecated_clippy_cfg_attr`, `duplicated_attributes`, `mixed_attributes_style`, `no_mangle_with_rust_abi`. Include nested predicates, conditionally compiled examples and namespaced attributes. Emit cfg checks even when the corresponding condition disables the item if established by the driver. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include nested predicates, conditionally compiled examples and namespaced attributes. Emit cfg checks even when the corresponding condition disables the item if established by the driver. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

The cfg family matched all 6 registered names on pinned inputs, 36 primary matches and 0 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`plrpzpyw`](https://github.com/foundlings/whippy/commit/3847379bd06a), [`qonqqlvw`](https://github.com/foundlings/whippy/commit/d937498b18cd).
