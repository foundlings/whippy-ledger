id: 0471cb7ca
kind: task
title: Keep decidable primitive casts out of the worker
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T19:37:22Z
discovered_from: 0470trpya
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#226](https://github.com/foundlings/whippy/issues/226)

## Scope

The source policy control now reports an ambiguous gap for shared.rs. One widening cast of a u8 parameter into u16 asks for two type facts and a slice-pointer check, although no active rule needs them.

Filter questions for direct, unshadowed numeric parameters converted to a different primitive type. Respect enabled cast checks, shadowing and alias uncertainty. Gate absolute-value checks on actual calls and slice-pointer checks on plausible pointer casts. Exclude general type inference, changes to gap reporting, and suppressing unresolved queries.

## Acceptance criteria

Record failing evidence for direct widening, same-type, reassigned or shadowed bindings, type aliases, abs calls and raw slice casts. Verify the default widening control has none of the three redundant questions, a requested widening check still reports, and ambiguous or active checks retain evidence. Match original driver locations and levels, run unchanged check-policy.py, pointer and cast controls, preserve the selected and broad replays and pass both integration gates.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Reproduce the issue in an independent control.
- [x] Verify the corrected queries and existing comparisons.
- [ ] Pass the selected profiles and both gates.
- [ ] Verify the landed changes, ledger and issue.
