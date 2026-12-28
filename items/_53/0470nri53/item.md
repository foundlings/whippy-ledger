id: 0470nri53
kind: task
title: Respect scoped minimum versions for approximate floating constants
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:15:53Z
discovered_from: 0470m56nn
evidence: qywxlxqw xvovlvyp
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470nri53` · Reviewed revision `0470nri7k`

## Scope

Four extra default-deny findings in ui/`min_rust_version_attr`.rs suggest constants that do not exist on the declared minimum Rust version. Missing scope boundaries can also hide warnings in sibling functions.

Handle direct local clippy::msrv attributes that gate availability of constants in `approx_constant`. Cover LOG2_10 at Rust 1.43 in two- and three-component versions and nested overrides. Reuse existing syntax and version handling with no new dependency or duplicate parser. Exclude full package version policy, generated attributes, automatic edits and changing unrelated lint semantics.

## Acceptance criteria

Keep separate red and green jj evidence. Match the six pinned starts and severity in ui/`min_rust_version_attr`.rs without the four extra findings and all 31 in ui/`approx_const`.rs. Compare original under, equal and above threshold controls with the pinned driver, including a scoped override and sibling. Verify changed and reverted scope against fresh Whippy. Require targeted lint and unit checks, both UI profiles, local and fresh-clone gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [x] Repeat the gate and the broad UI comparison on a fresh public clone.
- [x] Record the passing evidence and verify Qew completion.

## Observations

Verified 6 minimum-version and 31 approximate-constant primary sites with all four spurious findings removed. check-floating-msrv.py matched 8 original and 11 edited sites, including nested and sibling scopes and reversal.

Reviewed jj changes include [`qywxlxqw`](https://github.com/foundlings/whippy/commit/a5c714b3a148), [`xvovlvyp`](https://github.com/foundlings/whippy/commit/9374f5123737).
