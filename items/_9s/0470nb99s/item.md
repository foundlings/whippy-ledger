id: 0470nb99s
kind: task
title: Check undeclared Cargo feature values in conditional attributes
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T11:06:59Z
discovered_from: 0470mhb7m
evidence: nsssosql kssxvzql uuyotmoy uwpxyupk
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470nb99s` · Reviewed revision `0470nb9cm`

## Scope

Comparing Cargo and Whippy on two locked source replays found twelve missed `unexpected_cfgs` warnings. Whippy checks names, but treats every quoted feature as valid. Checking only enabled features would flag legitimate optional code.

Use the existing attribute observer to validate reached cfg and `cfg_attr` feature values against each package’s Cargo feature vocabulary. Preserve explicit check-cfg additions and unconstrained values, flag indeterminate declarations or build scripts as gaps. Include undeclared and disabled values, bare feature, attribute reachability and lint policy. Exclude cfg! expressions, generated code, validation of unrelated built-in values, automatic edits and compiling inspected crates.

## Acceptance criteria

Match all three itoa and nine arrayvec feature warnings at pinned primary starts and levels, with no extra built-in findings on those replays. Require matching live rustc and Clippy results for independent positive and negative conditions, disabled but declared features, parent allow and deny, nested predicates, explicit extensions, values(any()), and manifest-only edits and reversal in --serve. Keep build script and unknown declaration gaps and the existing name tests. Refresh coverage and pass local and fresh-clone gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

Three itoa and nine arrayvec feature primary sites matched without extra built-ins. check-cfg-features.py matched both drivers across seven policies and five served scans including manifest edits, reachability and fallbacks.

Reviewed jj changes include [`nsssosql`](https://github.com/foundlings/whippy/commit/2a9f1662c387), [`kssxvzql`](https://github.com/foundlings/whippy/commit/64583253c11f), [`uuyotmoy`](https://github.com/foundlings/whippy/commit/ddfc115e905d), [`uwpxyupk`](https://github.com/foundlings/whippy/commit/ebcf33696ed4).
