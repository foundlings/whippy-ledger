id: 04715cpfj
kind: task
title: Restore the shared compiler and fixture controls for the expanded registry
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:15:19Z
discovered_from: 0470umq59
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Follow-up to `0470umq59`

## Scope

The integration gate reports missing reference examples for new built-in lints. The selected UI workspace also lacks declared helper sources. Individual rule controls do not detect either omission.

Extend the original shared control for all 29 built-in names and the disposable selected UI workspace. Pin the new compiler sites, provision verified auxiliary sources, update the lock and both profiles and record the comparison. Keep the existing driver and independent compiler checks intact. No product rules, compilation of inspected packages or optional services.

## Acceptance criteria

Require every registered built-in to have a positive compiler site. Compare exact built-in multisets in Whippy, Clippy and rustc, apart from the single documented Clippy expectation. Test deletion and duplication. Check every declared auxiliary path and byte match and require successful locked metadata. Retain the 4,054 native and 4,063 compatibility sites and require a match for every registered Clippy lint without extras. Pass local and fresh public integration checks.

## Progress

- [x] Claim the reviewed revision in Qew.
- [x] Show the failure with a separate control.
- [x] Verify the focused changes and previous results.
- [ ] Verify integration locally and in a fresh public clone.
- [ ] Confirm landed change IDs and Qew evidence.

## Verification

[PR #272](https://github.com/foundlings/whippy/pull/272) · Red `ouqxpmlr` · Green `ltyxxzqo`

Eight focused tests passed. The two selected profiles retained all earlier matches. The ordinary scan recorded 5,458 matched sites, 4,978 misses and two unobserved expectations in one source.
