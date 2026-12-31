id: 04718523v
kind: task
title: Restore the 19-question disk shard census after unit pruning
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T18:12:07Z
discovered_from: 04717v3ez
---
Four unresolved calls kept their queries and three known values avoided them, but check-database.py stopped at the disk cold shard census before eviction checks.

Verify normal and test disk reuse, eviction and restoration after the separate per-file filtering correction in #293. Keep the unit-argument controls intact.

- [ ] Run the unchanged check-database.py, check-unit-demand.py, check-unit_calls.py, check-query-reuse.py and check-mode-cache.py under scripts with python3. Inspect cold and reused shard keys and compare edited reports with clean ones. 19 cold questions per mode, all reused on disk hit, ten independent questions retained on partial eviction, four unknown calls retained and three known values pruned. Require all scripts and integration gates to pass.
