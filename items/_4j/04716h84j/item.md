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
The direct driver reads priority conflicts without Cargo's lint flags. The package sets `clippy::all` to warn. PR #781 verified both configurations.

- [x] Compare Cargo.toml 14:1 and 18:1 with the bare driver, Cargo flags and explicit deny and allow. Both profiles reproduced two errors, two warnings and zero findings respectively.
- [x] Run `python3 scripts/check-version_policy.py`. Six served sequences matched fresh scans through lowered priority, equal level and reversal. Both inherited MSRV controls passed.
