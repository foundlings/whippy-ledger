id: 04716h84j
kind: issue
title: Match lint_groups_priority errors on manifest lines 14 and 18
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: nyyzmnzwnzly
---
MSRV edits pass but check-version_policy.py reports warnings for package and workspace conflicts where the pinned driver emits errors at 14:1 and 18:1.

Only lint_groups_priority at package and workspace scope, retaining the inherited MSRV controls.

- [ ] Run python3 scripts/check-version_policy.py with both profiles on BASE, LOWERED and restored BASE. Compare exact starts, levels and multiplicity with the pinned driver and retain the two MSRV level controls. Two errors at 14:1 and 18:1, zero lowered conflicts and two restored errors per profile, with unchanged served MSRV reversal.
