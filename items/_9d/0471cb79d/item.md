id: 0471cb79d
kind: task
title: Avoid worker queries for known unit-struct constructors
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T19:37:22Z
discovered_from: 0470trpth
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#224](https://github.com/foundlings/whippy/issues/224)

## Scope

The original module layout control now needs a worker for nine path initializers. All eight findings still agree in isolation, but unnecessary let_unit_value queries add a worker_missing gap.

Use existing file and module visits to recognize directly written unit-struct constructors in inline and out-of-line child modules, including explicit paths. Keep uncertain bindings, shadowing, constants, cfg-dependent declarations, aliases and re-exports on the semantic path. Exclude general resolution and fixes.

## Acceptance criteria

Require a failing independent driver control for direct module constructors and unit constants with identical spellings, scoped shadows and configuration uncertainty. Prove no unit requests for the established constructors, retain requests for ambiguous inputs, and check cold, served, edited and reverted reports. Require the unchanged check-module-files.py and check-unit_calls.py controls, zero lost pinned matches or added extras and both integration gates.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Reproduce the issue in an independent control.
- [x] Verify the corrected queries and existing comparisons.
- [ ] Pass the selected profiles and both gates.
- [ ] Verify the landed changes, ledger and issue.
