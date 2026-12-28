id: 0470t1ygj
kind: task
title: Check effective visibility before recommending Default
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:04:03Z
discovered_from: 0470qi1b7
evidence: vwqkoyqs tnqoxzuv
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470t1ygj` · Reviewed revision `0470t1yk7`

## Scope

A replay on the frozen 22-crate project produces an extra `new_without_default` at methods.rs line 108. A pub constructor in a private file module may not be externally reachable.

Reuse the existing exported function query for candidate constructors. Cover root definitions, explicit private file modules and direct public re-exports, standard and derived defaults. Preserve partial coverage on unavailable semantic evidence. Exclude full effective visibility parity, macro expansion and automatic fixes.

## Acceptance criteria

Compare independent positive and negative cases against the pinned driver in a package with out-of-line modules. Verify primary sites, levels, re-export edits and reversal, remove the extra on the frozen project and retain the 106 matched sites. Protect all existing constructor controls and selected locations. Run both gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

Both alias edits matched two reachable constructors and kept hidden and default-providing cases quiet. The full selected constructor sample retained 16 sites. Cold and warm frozen workspace reports agreed on all previous 106 matches and removed the methods.rs extra.

Reviewed jj changes include [`vwqkoyqs`](https://github.com/foundlings/whippy/commit/fd6e0baaa58d), [`tnqoxzuv`](https://github.com/foundlings/whippy/commit/313df097996f).
