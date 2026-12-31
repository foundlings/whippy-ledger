id: 04718u0fw
kind: task
title: Match the actual filter in retain assignments
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:26:05Z
discovered_from: 0470umq59
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#241](https://github.com/foundlings/whippy/issues/241)

## Scope

The frozen worker filters inside a flat_map closure. Scanning every expression as text mistakes that nested filter for the collected iterator and adds a false manual_retain warning.

Inspect the assignment and its direct iterator chain structurally. Keep simple self-replacement coverage and MSRV guards. Exclude full iterator equivalence, further collection methods and fixes.

## Acceptance criteria

Exercise direct self-replacement with spacing variations, a different destination, nested filter in flat_map, intermediate transformations and lookalike methods. Require exact locations and levels against pinned Clippy in both profiles, no extra manual_retain on the frozen project and no regression in scripts/check-iter_loops.py. Preserve existing matches in both selected UI profiles and pass the combined local and fresh public gates.

The committed red control fails before the fix. Afterward the positive and quiet cases agree with the driver and clean and warm frozen results agree.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Commit and reproduce the failing control.
- [x] Verify the corrected rule and the frozen project.
- [ ] Verify selected UI profiles and both gates.
- [ ] Land the proof and check the ledger and issue.
