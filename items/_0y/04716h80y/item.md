id: 04716h80y
kind: issue
title: Isolate import-rename edits and malformed per-rule settings
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: tooputvrzmmt
---
The old combined edit kept import renaming active and could hide stale results for the other settings.

- [x] Run python3 scripts/check-policy_settings.py. Both profiles matched 11 served states against clean results and pinned locations, including four independent reversals. Disabled and allowed cases were quiet, deny escalated every site and four malformed settings per profile returned status 2 with clippy_config_parse.
