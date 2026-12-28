id: 04717v3ez
kind: task
title: Skip mutable key queries on unrelated type paths
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:06:18Z
discovered_from: 04715cpfj
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#250](https://github.com/foundlings/whippy/issues/250)

## Scope

The combined gate sends two new builtin_type_path questions for Option<u8> in each cache mode. Ordinary non-map functions also ask these questions during dependency replay, increasing work and breaking exact query checks.

Restrict the mutable_key_type path questions to plausible written map or set keys. Preserve direct and renamed standard collections and interior-mutable types, with semantic proof before emitting. Exclude compiler execution on inspected crates, new lints, full alias analysis and changes to existing cache assertions.

## Acceptance criteria

Add a failing control for irrelevant paths and positive collection cases with renames. Preserve the exact existing normal and test question sets in scripts/check-mode-cache.py and the per-file questions in scripts/check-query-reuse.py. Require scripts/check-api_types.py and both selected profiles with no lost matches or new extras. Run the combined full local and fresh public gates.

Unrelated written shapes cause no mutable key query. True collection keys still have to resolve, and all earlier comparisons remain intact.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Reproduce the extra questions and commit a failing control.
- [x] Verify both cache controls and the rule controls after the change.
- [ ] Verify the selected profiles and run both full gates.
- [ ] Land the proof and check the ledger and issue.
