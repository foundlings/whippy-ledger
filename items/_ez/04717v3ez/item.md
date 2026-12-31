id: 04717v3ez
kind: task
title: Remove 13 unrelated zero_sized_map_value requests from query reuse
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:06:18Z
discovered_from: 04715cpfj
---
The mutable-key probe now passes with four key questions but check-query-reuse.py sees three extra zero_sized_map_value requests on each independent file and the provider plus two on each user.

Reject non-map candidates before requesting value layout, preserving alias and inferred map cases. The disk shard census is tracked in #294.

- [ ] Run scripts/check-query-reuse.py unchanged, scripts/check-mode-cache.py, scripts/check-key-demand.py and scripts/check-api_types.py with python3. Retain real HashMap and BTreeMap zero-sized values and reject nonzero controls against the driver. Zero excess questions across all five files in both modes, four positive key questions and no loss of map diagnostics, with all four scripts exiting zero and the combined gates passing.
