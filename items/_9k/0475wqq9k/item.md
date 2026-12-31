id: 0475wqq9k
kind: task
title: Clear 50 existing strict Clippy errors in whippy-syntax-rules
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T01:52:05Z
discovered_from: 0473duk1m
evidence: ksktwlll
---
Rust 1.100 reported 48 library errors and two test casts. The separate syntax cleanup retains local, reasoned fallback arms and leaves the workspace lint policy unchanged.

- [x] Pass strict syntax Clippy and all 340 syntax unit tests.
- [x] Verify unchanged ordinary UI records and 9,341 diagnostic rows.
