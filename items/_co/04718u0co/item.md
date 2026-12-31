id: 04718u0co
kind: task
title: Count map bindings used by macros
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:26:05Z
discovered_from: 0470umq59
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#241](https://github.com/foundlings/whippy/issues/241)

## Scope

The frozen report writer consumes both the key and the value. Counting only parsed name references misses the key passed through writeln! and adds a false for_kv_map warning.

Handle wildcard and underscore-prefixed patterns and references from written macro inputs in for_kv_map. Keep standard map identity and borrowed-iteration guards. Exclude general macro execution and full dataflow.

## Acceptance criteria

Exercise bare wildcards, unused and used underscore bindings, use inside a formatting macro, both directions and a non-map. Require exact locations and levels against pinned Clippy in both profiles, no extra for_kv_map on the frozen project and no regression in scripts/check-container_idioms.py. Preserve existing matches in both selected UI profiles and pass the combined local and fresh public gates.

The committed red control fails before the fix. Afterward the positive and quiet cases agree with the driver and clean and warm frozen results agree.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Commit and reproduce the failing control.
- [x] Verify the corrected rule and the frozen project.
- [ ] Verify selected UI profiles and both gates.
- [ ] Land the proof and check the ledger and issue.
