id: 0470umq59
kind: task
title: Review the next 20 rule families in separate pull requests
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:36:00Z
discovered_from: 0470uhies
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470umq59` · Reviewed revision `0470umqdy`

## Scope

Parallel rule authors need separate reviews with identifiable issues, implementation decisions and live test evidence. The previous instructions only described a main-branch push.

Use one reviewed jj branch and one Qew-managed GitHub PR for each of issues 220 through 239. Link the exact issue and Qew ID, show a verification checklist and record red and green changes. Keep rule, group, test and delivery links many-to-many. Update the contributor instructions. Exclude previous batches, unrelated work, releases, squash merges and changing the goal of existing issues.

## Acceptance criteria

Require exactly 20 distinct agent PRs with 20 distinct issue and Qew pairs. Read each description back, confirm individual checks and evidence, and verify the separate red and green jj changes in reviewed public main. Retain prior results, run the combined local and public fresh-clone gates, and verify Qew completion and public checklist states.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [ ] Require exactly 20 distinct agent PRs with 20 distinct issue and Qew pairs. Read each description back, confirm individual checks and evidence, and verify the separate red and green jj changes in reviewed public main. Retain prior results, run the combined local and public fresh-clone gates, and verify Qew completion and public checklist states.
