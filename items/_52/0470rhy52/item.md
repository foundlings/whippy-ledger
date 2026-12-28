id: 0470rhy52
kind: task
title: Compare integer pattern values before recommending an arm merge
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:32:33Z
discovered_from: 0470qnzco
evidence: rsyprqop klsutppp
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470rhy52` · Reviewed revision `0470rhy9t`

## Scope

The driver keeps two identical bodies apart when an intervening arm overlaps both. Whippy treats 0x1 and 1 as disjoint, producing a recommendation that could change the result.

Normalize signed and unsigned integer literal patterns used in `match_same_arms`, including grouped, radix, suffix and negative forms. Keep unknown literal values conservative. Use the existing typed arm analysis. Exclude generated patterns, floating arithmetic proofs, range exhaustiveness, project compilation and automatic edits.

## Acceptance criteria

Pin a same-value overlap control with a genuinely disjoint edit and reversal. Require matching first and companion starts from the driver, exact first starts and levels from Whippy, independent quiet guards for alternate integer spellings, and no lost selected matches in either profile. Run the complete gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

Removed eight false arm merges for equivalent integer spellings. Both primary and companion spans matched one original and seven edited driver pairs with a verified reversal.

Reviewed jj changes include [`rsyprqop`](https://github.com/foundlings/whippy/commit/389223bec21c), [`klsutppp`](https://github.com/foundlings/whippy/commit/733a13162e1b).
