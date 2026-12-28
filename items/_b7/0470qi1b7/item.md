id: 0470qi1b7
kind: task
title: Combine 159 Clippy checks and measure their coverage across fixtures and projects
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:12:11Z
evidence: qvuvuuny wywvkssl rntvvnyw vvpyzkww qlwwxsmo
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470qi1b7` · Reviewed revision `0470qi1ge`

## Scope

Independent implementations compete for syntax and worker scheduling and can introduce duplicate findings, extra sites or stale results outside their own controls. Extending the existing iterator chain already hits a compiler recursion limit.

Integrate the 20 reviewed tasks from 0470pngab through 0470pnifk. Keep rule, evidence, mode and group relationships many-to-many. Extend the existing typed collections in independent passes without new dependency edges, a higher recursion limit or a central rule owner. Use the existing selected and broad comparison machinery, saved original project controls and existing gate. Exclude project compilation, automatic fixes, complete lint parity and runtime performance guarantees.

## Acceptance criteria

Retain each contributor red and green change as an ancestor. Check all 159 names against their pinned upstream decisions, individual rule tests and documented limits. Require positive and negative driver controls plus edited and reversed comparisons for all 20 families. Retain every previous selected primary occurrence and multiplicity in both profiles with zero extras. Add a verified UI source and at least one matched primary site for each new name, preserving unavailable cases as open work. Recount all 10438 scored broad sites and report extras, failures and unsupported inputs. Replay the frozen project comparisons. Verify reviewed main with both gates, fresh broad replay and mirrored evidence.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

All 52 contributor changes retained. The 159 new checks matched 1841 ordinary sites across 20 driver families. With the separate Cow rule, the combined selected profiles matched 4054 and 4063 of 4553 sites, no extras or prior losses. Ordinary replay matched 4076, missed 6360, failed on two sites and found no extras or level differences out of 10438. Source replays matched five and seventeen, the frozen project matched 106 of 205.

Reviewed jj changes include [`qvuvuuny`](https://github.com/foundlings/whippy/commit/49ffdf10c62d), [`wywvkssl`](https://github.com/foundlings/whippy/commit/22e0288aca22), [`rntvvnyw`](https://github.com/foundlings/whippy/commit/9ca45d36b499), [`vvpyzkww`](https://github.com/foundlings/whippy/commit/3620e79de466), [`qlwwxsmo`](https://github.com/foundlings/whippy/commit/fe1cb84d2334).
