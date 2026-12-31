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
evidence: wwpymszrnrou
---
The original cold fixture asked 13 unrelated map layout questions across five files. Preserve renamed imports, aliases, inferred map values and nonzero controls.

- [x] Run python3 scripts/check-query-reuse.py unchanged through all 20 requests with zero extra questions. Check mode-cache, key-demand, api_types and zero-sized-map-values under scripts with python3. Four key paths and all 27 ordinary map findings remain.
