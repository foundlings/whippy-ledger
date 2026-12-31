id: 0473duk1m
kind: task
title: Reject 100 ineligible calls before generic borrow lookup
parent: 0470dj4c6
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-29T19:57:40Z
discovered_from: 0473dor0e
evidence: slpvwqutoqks
---
The early argument filter avoids file-wide work for ineligible direct calls and Command arguments. See docs/measurements.md for the three pairs of Syn measurements and the shared-host timing caveat.

- [x] Count zero expensive lookups on 100 irrelevant calls and one per positive.
- [x] Compare nine complete reports, lint status and all 9,341 ordinary UI diagnostics.
- [x] Run strict syntax Clippy in the sole build workspace and verify the same tree with fresh public clone edit and live replay gates.
