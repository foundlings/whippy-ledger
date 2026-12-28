id: 0470se0h4
kind: task
title: Check suspicious_to_owned and avoid duplicate implicit_clone on Cow
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:50:40Z
discovered_from: 0470qi1b7
evidence: nsolvuwv wuuqpzpp
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470se0h4` · Reviewed revision `0470se0qn`

## Scope

Four pinned Cow calls produce `implicit_clone` instead of the default `suspicious_to_owned`. A separate driver control confirms that both owned and borrowed Cow receivers require the latter diagnostic.

Recognize resolved calls to standard ToOwned on Cow using the existing typed worker and rule interfaces. Distinguish the diagnostic even if the more specific lint is allowed. Keep ordinary String and other implicit clones separate. Exclude generated calls, user implementations, general method-chain normalization and automatic edits.

## Acceptance criteria

Read the upstream method dispatch and lint decision, link both and add a separate module and test. Match the driver on owned, borrowed and aliased Cow, clone, `into_owned`, ordinary String, custom methods and allow and deny levels through clean and served edits and reversal. Require all four pinned `suspicious_to_owned` sites and zero duplicate `implicit_clone`, preserve all previous matches and pass both gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined integration checks with `sh scripts/gate.sh --full`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

All four Cow sites and the ordinary String control matched through the edit and reversal. A shared worker query preserved all 15 pinned implicit clones plus four Cow sites without cross-reporting when suppressed.

Reviewed jj changes include [`nsolvuwv`](https://github.com/foundlings/whippy/commit/0154d1593d27), [`wuuqpzpp`](https://github.com/foundlings/whippy/commit/43c1ed52232e).
