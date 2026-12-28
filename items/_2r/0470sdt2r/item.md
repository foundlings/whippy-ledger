id: 0470sdt2r
kind: task
title: Remove branch, Markdown, comparison and indexing false positives
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:50:33Z
discovered_from: 0470qi1b7
evidence: ryypnsur rklwnpuk smmwzomo oyuzqmwo
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470sdt2r` · Reviewed revision `0470sdtc9`

## Scope

Combining the new checks yielded 21 unexpected sites outside the Cow overlap. A separate driver probe reproduced divergent comments before statements, list and conditional fences, primitive extrema from methods and immediate indexing of vec literals.

Match upstream comment checks before and between statements and before the tail expression. Keep differences inside or after tail expressions separate. Respect code fences at list starts and ambiguous conditional docs. Restrict absurd comparisons to proven integer extrema and distinguish a temporary vector indexed immediately from a local indexed later. Exclude expanded macros, full Markdown parsing, range proofs, new dependencies and fixes.

## Acceptance criteria

Add original driver controls that previously fail for all four names. Require precise sites including same comments, comments after a tail expression, unequal comments, fences, ordinary identifier prose, primitive constants and methods, indexed temporaries and vector iteration. Recheck all four through edits and reversal. Remove all 21 related extras from the 10438-site comparison and retain every prior match, including the earlier native and Clippy selected sites. Pass local and fresh gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

Compared nine original and nine edited sites with the driver through a served reversal. Removed all 21 related extras and retained 102 matched sites across the four checks, including leading item comments.

Reviewed jj changes include [`ryypnsur`](https://github.com/foundlings/whippy/commit/00426a24b745), [`rklwnpuk`](https://github.com/foundlings/whippy/commit/dcc09eb0b119), [`smmwzomo`](https://github.com/foundlings/whippy/commit/ada1f1107e68), [`oyuzqmwo`](https://github.com/foundlings/whippy/commit/3eb679a7784c).
