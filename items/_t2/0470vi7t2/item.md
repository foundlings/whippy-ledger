id: 0470vi7t2
kind: task
title: Check non-normalized Unicode literals
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T13:54:22Z
discovered_from: 0470qi1b7
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `0470vi7t2` · Reviewed revision `0470vi8f6` · Follow-up to `0470qi1b7`

## Scope

Whippy misses a non-NFC string containing a Kelvin sign in the frozen project. It also has no registered unicode_not_nfc check.

Use the pinned literal guard on written Unicode literals with canonical normalization. Inspect existing dependencies before considering a permissive normalization library. Preserve interaction with non_ascii_literal. Exclude manual per-character exceptions, proc macros and fixes.

## Acceptance criteria

Match independent Kelvin sign and combining-mark positives plus normalized, escaped, ASCII, allowed and competing-lint negatives against the driver. Check fresh, served, edited and reverted results, the single ordinary UI site and the frozen literal. Preserve both profiles and pass the public gates.

## Progress

- [x] Claim the reviewed revision in Qew.
- [x] Reproduce the gap with a separate failing control.
- [x] Implement the change and verify the targeted comparisons.
- [ ] Pass the combined gate and verify the public replay.
- [ ] Verify the recorded evidence in the ledger.
