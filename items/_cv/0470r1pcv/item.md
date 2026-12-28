id: 0470r1pcv
kind: task
title: Apply the two indexing exemptions only at their intended sites
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T12:23:04Z
discovered_from: 0470qnzco
evidence: umxrppqm uppmlwut
---
[#160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470r1pcv` · Reviewed revision `0470r1pgd`

## Scope

The source audit found that allow-indexing-slicing-in-tests is parsed but ignored, and suppress-restriction-lint-in-const can suppress runtime indexing and string slicing everywhere. These paths can disagree with Clippy in both directions.

Use existing syntax, target, lint settings and site selection for `indexing_slicing`, `out_of_bounds_indexing` and `string_slice`. Cover written index and range expressions in ordinary functions, direct tests, inline cfg(test) helpers, a tests/ integration root, constant items, inline constants and constant functions. No new parser, project build, full cfg inheritance through external modules, opaque macros or changes to unrelated exemptions.

## Acceptance criteria

Reproduce missing and extra diagnostics on independent controls before changing behavior. Compare with the pinned driver for each combination of both flags, a nonstandard test target and a conventional integration root. Require exact codes, starts, multiplicity and levels. Runtime indexing and string slicing must remain observable under the const setting, and the test exemption must retain proven bounds errors. Verify configuration-only edits and reversals against clean, retain all selected matches with no extras in both modes and pass both gates.

## Progress

- [x] Review the Qew scope and acceptance criteria before starting.
- [x] Verify the delivery against the scoped controls or source review.
- [x] Pass the combined local gate with `sh scripts/gate.sh`.
- [x] Land the reviewed changes on `main`.
- [ ] Repeat the gate and the broad UI comparison on a fresh public clone.
- [ ] Record the passing evidence and verify Qew completion.

## Observations

check-index-context.py matched 22, 14, 11 and 6 locations under the four test and const combinations, all 53 with no extras. Configuration-only edits and restoration matched clean scans.

Reviewed jj changes include [`umxrppqm`](https://github.com/foundlings/whippy/commit/a066ea20dc1a), [`uppmlwut`](https://github.com/foundlings/whippy/commit/53ffbd174228).
