id: 04718523v
kind: task
title: Avoid unit argument queries when syntax proves a non-unit value
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:12:07Z
discovered_from: 04717v3ez
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found during [#293](https://github.com/foundlings/whippy/issues/293)

## Scope

After removing unrelated map-key lookups, the cache controls still request unit evidence for a string literal and a direct call to a local function returning a literal. Repeated scans pay for these questions in every mode.

Prune unit_arg requests for unambiguously value-producing literals and direct calls to uniquely defined local free functions whose result is syntactically non-unit. Keep evidence for unknown, shadowed, unit-returning or conditionally defined functions. Preserve actual issue detection and the existing cache expectations. No new symbol database, changes to macros or processing of generated code.

## Acceptance criteria

Commit an independent red control for literal and local value arguments. Prove the queries disappear and true units, shadowed functions and unknown calls retain evidence. Require the existing unit rule control, check-mode-cache, check-query-reuse and check-database unchanged, retained selected and broad matches without new extras, and combined local and public gates.

Whippy reports the same proven unit calls with fewer questions. All pre-existing assertions remain intact.

## Progress

- [ ] Claim the reviewed revision.
- [ ] Reproduce the extra queries with a failing control.
- [ ] Check unit findings and cache reuse.
- [ ] Verify both profiles and the full local and public gates.
- [ ] Confirm the landed changes and ledger.
