id: 0470vi73v
kind: task
title: Report distinct diagnostic sites alongside strict occurrence counts
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:54:22Z
discovered_from: 0470qi1b7
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470vi73v` · Reviewed revision `0470vi7uo` · Follow-up to `0470qi1b7`

## Scope

On a frozen 22-crate run, the 205 Cargo diagnostics contain 121 unique combinations of lint, primary location, target and level. Eighty-four repeated occurrences have no recorded mode. The raw count alone can misdirect implementation work.

Add a separate distinct-site view keyed by lint, primary start, target, recorded mode and level to the existing saved-report comparison and its documentation. Retain the multiset, explicit build modes, missing mode flags, fixes, failure accounting and exit behavior. No new dependencies, unverified inference about duplicate causes or project builds.

## Acceptance criteria

Require independent synthetic controls for repeated and shifted diagnostics, level differences, known mode differences, unnamed modes, separate targets, missing sources, repeated replacements, failures and a strict mismatch that survives equal distinct counts. Verify the frozen run has 205 reference occurrences, 121 distinct sites, 106 exact distinct matches, 15 distinct misses and zero distinct extras while the raw result stays 106 matches and 99 missing. Check the two holdouts and public gates.

## Progress

- [x] Claim the reviewed revision in Qew.
- [x] Reproduce the gap with a separate failing control.
- [x] Implement the change and verify the targeted comparisons.
- [ ] Pass the combined gate and verify the public replay.
- [ ] Verify the recorded evidence in the ledger.
