id: 0470m55zr
kind: issue
title: Detect redundant pattern components and match syntax
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T10:43:00Z
evidence: rssuunql qttooyqn
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470m55zr` · Reviewed revision `0470m57yv`

## Scope

Whippy misses 7 related Clippy checks on ordinary projects. `redundant_at_rest_pattern`, `unneeded_field_pattern`, `unneeded_struct_pattern`, `match_ref_pats`, `match_single_binding`, `infallible_destructuring_match`, `match_bool` are untracked by the current scanner.

Implement partial checks for `redundant_at_rest_pattern`, `unneeded_field_pattern`, `unneeded_struct_pattern`, `match_ref_pats`, `match_single_binding`, `infallible_destructuring_match`, `match_bool`. Include guards, nontrivial patterns, rest syntax, mutable and borrowed bindings. Exclude shapes requiring speculative type inference. Use default settings and supported written inputs. Exclude full parity, unproven behavior, generated code and automatic fixes.

## Acceptance criteria

Compare at least one positive and one negative original example per lint with the pinned Clippy driver. Pin code, primary start, multiplicity and severity. Verify suppression, at least one escalated level, and compare complete served reports with clean on an edit and reversal. Include guards, nontrivial patterns, rest syntax, mutable and borrowed bindings. Exclude shapes requiring speculative type inference. Record explicit coverage gaps and a pinned UI reference per name. Preserve earlier selected matches with no extra selected Clippy findings in either profile. Pass local and fresh clone gates. Every named lint matches its driver controls, suppressed and negative cases are quiet, and complete edited reports agree. Both full gates pass. No prior selected site is lost or extra selected finding added.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

The patterns family matched all 7 registered names on pinned inputs, 107 primary matches and 5 misses. No selected extras. Its independent driver controls and full report edits and reversal passed, with every earlier primary match retained in both modes.

Reviewed jj changes include [`rssuunql`](https://github.com/foundlings/whippy/commit/9999c337f099), [`qttooyqn`](https://github.com/foundlings/whippy/commit/6139f4b50e7c).
