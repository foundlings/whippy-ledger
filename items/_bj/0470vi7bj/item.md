id: 0470vi7bj
kind: task
title: Recognize negated predicates and compound Boolean expressions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:54:22Z
discovered_from: 0470qi1b7
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470vi7bj` · Reviewed revision `0470vi81m` · Follow-up to `0470qi1b7`

## Scope

Eight of the fifteen distinct misses on the frozen project involve negated predicates. Two others are conjunctions of negated expressions. The existing nonminimal_bool rule misses all ten.

Extend nonminimal_bool to standard Option and Result predicates and supported direct closures with invertible bodies. Cover direct assertions and De Morgan simplifications that preserve evaluation order and effects. Respect minimum versions and custom receivers. Exclude general minimization, executing expansion code and automatic edits.

## Acceptance criteria

Use the upstream Boolean decision and pin original driver cases for standard pairs, direct closure bodies, assertions, compound negation, evaluation order, a custom shadow, a non-invertible closure, minimum-version boundaries and lint levels including edits and reversal. Retain earlier UI occurrences without added extras in both profiles. Resolve all ten distinct nonminimal_bool misses on the frozen project, without duplicating earlier findings. Verify public gates.

## Progress

- [x] Claim the reviewed revision in Qew.
- [x] Reproduce the gap with a separate failing control.
- [x] Implement the change and verify the targeted comparisons.
- [ ] Pass the combined gate and verify the public replay.
- [ ] Verify the recorded evidence in the ledger.
