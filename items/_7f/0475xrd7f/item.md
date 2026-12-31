id: 0475xrd7f
kind: task
title: Restore strict workspace Clippy across resolved rules, worker and CLI
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T02:12:53Z
discovered_from: 0472j6d6x
evidence: vzvsupxzsrnl
---
The full gate for #382 failed at workspace Clippy. The baseline on dee2ec5d had 85 distinct resolved-rule sites, 81 worker sites and six CLI sites.

- [x] Pass Rust 1.100 strict all-target workspace Clippy without changing workspace policy.
- [x] Run all 423 tests in the three affected packages.
- [x] Rebuild the release pair and verify the saved UI records without changes.
