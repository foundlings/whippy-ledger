id: 0472a6379
kind: issue
title: Reuse selected UI preparation across verification profiles
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-29T06:48:08Z
discovered_from: 04729tfdm
evidence: qupqyrllnrum
---
The selected replay verified 1,210 blobs twice. Keep the scanner invocations isolated and share only fixture staging and the captured binaries.

- [x] Trace one preparation and three scans in python3 scripts/compare-ui.py --both. All five outputs matched the separate runs byte for byte. One isolated trial took 32.95 seconds versus 42.29 seconds.
- [x] Verify site, severity, routing and denied mutations, baseline CLI and build-free edit gate with python3 -m unittest discover -s scripts. All 124 tests passed.
