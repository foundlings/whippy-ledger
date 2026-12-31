id: 0470vi7ge
kind: task
title: Recognize unnecessary wrappers in success-only functions
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:54:22Z
discovered_from: 0470qi1b7
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470vi7ge` · Reviewed revision `0470vi8a2` · Follow-up to `0470qi1b7`

## Scope

The frozen workspace still misses two unnecessary_wraps locations. One is a test helper returning Result and one is a method on a non-exported type.

Read the pinned return and visibility decisions and correct written success-only return cases with proven reachability. Preserve negative controls for error paths, question-mark propagation, external APIs under the configured policy and incompatible closures. Exclude macro-body execution, general control flow reconstruction and fixes.

## Acceptance criteria

Reproduce the two shapes on independent Rust functions and match the driver, levels and edited reversal. Verify the two distinct frozen locations, keep the existing three ordinary UI results and no added selected extras in either profile, and pass local and fresh gates.

## Progress

- [x] Claim the reviewed revision in Qew.
- [x] Reproduce the gap with a separate failing control.
- [x] Implement the change and verify the targeted comparisons.
- [ ] Pass the combined gate and verify the public replay.
- [ ] Verify the recorded evidence in the ledger.
