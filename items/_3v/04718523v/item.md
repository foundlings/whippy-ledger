id: 04718523v
kind: task
title: Verify 14 normal and 19 test answers across disk eviction
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:12:07Z
discovered_from: 04717v3ez
evidence: wwpymszrnrou
---
The old combined census missed the normal graph. The test-only module adds five questions in test mode.

- [x] Run python3 scripts/check-database.py for 23 scans. Verify shard sizes 4+5+5 normal and 4+5+5+5 test, stable keys on hit, partial reuse of five and ten and restoration on reversal.
- [x] Run the unchanged query-reuse, mode-cache, unit-demand and unit_calls checks under scripts with python3. Retain four unknown calls and prune three known values.
