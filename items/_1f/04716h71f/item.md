id: 04716h71f
kind: issue
title: Recognize imported Hash with both Borrow<str> and Borrow<[u8]>
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: murwvxlpsumy
---
The scanner missed an imported Hash implementation when both qualified Borrow views were present. General alias resolution remains outside this check.

- [x] Run python3 scripts/check-trait_contracts.py in both profiles against the pinned driver. Preserve six prior controls, compare both warning spellings at 4:6 with exact messages and require no warning for one borrow or a local trait. All six served reversals matched clean reports.
