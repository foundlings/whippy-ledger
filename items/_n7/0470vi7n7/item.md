id: 0470vi7n7
kind: task
title: Detect stable sorting of primitive slices
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:54:22Z
discovered_from: 0470qi1b7
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470vi7n7` · Reviewed revision `0470vi8bs` · Follow-up to `0470qi1b7`

## Scope

A collected vector of borrowed strings in a frozen integration test is sorted stably. The stable_sort_primitive check is unregistered and all seven indexed sites are unobserved.

Use the pinned standard slice method decision and the existing typed worker to confirm supported primitive element types, including borrowed strings. Exclude unproven aliases, custom methods, unexpanded macros and edits.

## Acceptance criteria

Compare original positive, negative, alias, user method, already unstable and composite element cases against the driver with levels, edits and reversal. Match the frozen sort location, at least one verified selected UI example, retain all earlier matches without extras in either profile and pass the full public gates.

## Progress

- [x] Claim the reviewed revision in Qew.
- [x] Reproduce the gap with a separate failing control.
- [x] Implement the change and verify the targeted comparisons.
- [ ] Pass the combined gate and verify the public replay.
- [ ] Verify the recorded evidence in the ledger.
