id: 04719inbj
kind: task
title: Check borrowed and character retain patterns
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:40:27Z
discovered_from: 04718u0fw
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Found while verifying [#295](https://github.com/foundlings/whippy/issues/295)

## Scope

The assignment matcher now has 15 of 38 pinned manual_retain locations. Twenty-two borrowed iterator forms and a filtered character stream still allocate a replacement collection without a warning.

Support direct standard `iter().filter(...).copied()` or `cloned()` and `chars().filter(...).to_owned()` before collect on the same simple name. Require a compatible closure pattern, standard receiver and written MSRV. Exclude indirect iterator chains, richer places, complete method resolution and suggestion edits.

## Acceptance criteria

Commit a failing positive and negative driver comparison for borrowed sequences and strings. Include non-reference bindings, a changed destination, custom methods, explicit collect types and written MSRV negatives. Require 38 of 38 ordinary manual_retain locations against the pinned UI with zero extras, exact independent driver starts and levels in both profiles, no regressions in the frozen project or selected profiles and both combined gates.

Direct standard forms match, ambiguous or structurally different forms stay quiet, and the implementation stays independent of compilation of scanned packages.

## Progress

- [x] Claim the reviewed Qew revision.
- [x] Commit and reproduce the failing control.
- [x] Verify the corrected rule and the frozen project.
- [ ] Verify selected UI profiles and both gates.
- [ ] Land the proof and check the ledger and issue.
