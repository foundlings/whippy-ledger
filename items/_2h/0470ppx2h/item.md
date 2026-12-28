id: 0470ppx2h
kind: task
title: Correct reproduced default diagnostics exposed by the source review
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:55:47Z
discovered_from: 0470pa4ab
evidence: snlntlmv nsmmtuvp tslnsqwt
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470ppx2h` · Reviewed revision `0470ppx2i`

## Scope

The release sweep surfaced extra findings on panic handlers, imported macros and derived declarations. Independent driver inputs also showed a false constant verdict after truncating a shift and a missed line-leading Boolean operator.

Cover written panic handlers, direct same-scope macro re-exports, visible outer attributes, local minimum versions on packed representation, comments between a let and its return, one nested explicit static lifetime form, Boolean conjunctions in arrays and fixed-width shifts in primitive mask comparisons. Include originals that trigger each difference and nearby quiet or reporting controls. Exclude project builds, type complexity, generic cfg expansion, lint fixes and complete parity.

## Acceptance criteria

Demonstrate original pinned-driver controls for each affected rule and keep positive and negative sites on each side of the new guard. Preserve the 2207 and 2216 earlier selected matches and zero extras. Remove the four panic handler and two macro re-export extras from the 943-source comparison. Resolve each of the six outer attribute extras or document a live independently reproduced disagreement with the release harness. Keep all 130 pinned mask sites and the full 756-case operator matrix. Verify clean and served after an edit and reversal, and pass both full gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

Eight decision boundaries matched 15 original and 18 edited driver findings through reversal. The broad replay removed four panic, two re-export and six attribute extras. Preserved all selected occurrences, 130 pinned mask sites and 756 comparison controls.

Reviewed jj changes include [`snlntlmv`](https://github.com/foundlings/whippy/commit/bfcfb192bc02), [`nsmmtuvp`](https://github.com/foundlings/whippy/commit/17c30e206671), [`tslnsqwt`](https://github.com/foundlings/whippy/commit/f2f87a58c7fc).
