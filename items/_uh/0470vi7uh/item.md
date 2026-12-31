id: 0470vi7uh
kind: task
title: Check unnecessary Debug formatting at supported value sites
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:54:22Z
discovered_from: 0470qi1b7
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470vi7uh` · Reviewed revision `0470vi8ja` · Follow-up to `0470qi1b7`

## Scope

The remaining distinct format miss is a debug-formatted captured OsString. The corresponding lint has no registered coverage and 16 ordinary UI sites.

Use the pinned type and minimum-version restrictions, the existing format parser and typed worker. Cover supported direct captures and statically proven declarative forwarding through an ordinary error macro. Do not execute expansion code, infer behavior from a macro name alone, or suggest edits.

## Acceptance criteria

Require original driver comparisons for direct and forwarded format arguments, a synthetic lookalike, debug implementation, test function, unproven type, a minimum-version boundary and lint levels. Verify clean, served and reversal, the frozen worker site, at least one verified UI hit without added selected extras, and full local and public gates.

## Progress

- [x] Claim the reviewed revision in Qew.
- [x] Reproduce the gap with a separate failing control.
- [x] Implement the change and verify the targeted comparisons.
- [ ] Pass the combined gate and verify the public replay.
- [ ] Verify the recorded evidence in the ledger.
