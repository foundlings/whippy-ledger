id: 0470uhies
kind: task
title: Connect the breadth checklist to issues, reviews and verification
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:33:33Z
discovered_from: 0470qi1b7
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470uhies` · Reviewed revision `0470uhifm`

## Scope

The public breadth epic and the checked delivery mirror show IDs and claim state without the acceptance checklist. The delivery plan cannot identify the exact set of work in each integration or distinguish landed code from verified evidence.

Cover the 78 existing delivery records in epic C through issue 239 and the epic itself. Add human-readable checklists with Qew IDs, public GitHub issue links and distinct implementation and verification states. Link the reviewed change evidence where it exists. Use Qew as the authority, preserve reviewed terms and existing human text. Exclude modifying other projects, private paths, unrelated older items, or manufacturing retrospective PRs.

## Acceptance criteria

Check all 78 existing delivery IDs and issue links against Qew. Require no omissions, duplicate entries or false completion. Verify rendered GitHub bodies for the epic and each covered delivery, preserve each reviewed revision and distinguish the two integrated sets from the next unimplemented set. Reconcile statuses after gates and check the ledger and public links.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [ ] Check all 78 existing delivery IDs and issue links against Qew. Require no omissions, duplicate entries or false completion. Verify rendered GitHub bodies for the epic and each covered delivery, preserve each reviewed revision and distinguish the two integrated sets from the next unimplemented set. Reconcile statuses after gates and check the ledger and public links.
