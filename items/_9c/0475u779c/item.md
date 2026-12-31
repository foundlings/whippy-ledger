id: 0475u779c
kind: task
title: Prune value self and primitive returns from inherent use_self requests
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T01:00:27Z
discovered_from: 04717v3ez
evidence: wwpymszrnrou
---
The signature mutation asked about self.0 and a primitive return unrelated to the receiver type.

- [x] Run python3 scripts/check-query-reuse.py unchanged and compare expression, inherent signature and trait use_self controls with the pinned driver. Preserve aliases and self-qualified paths in focused Rust tests.
