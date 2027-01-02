id: 047anyjfa
kind: issue
title: Expose a bounded source inventory to native rules
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
evidence: rnoxvpry mqvmylzv tlnkswqo qklmpqvr ronlpmku
---
Active Cargo modules omit unreferenced source files needed by repository checks.

Opt-in user-approved relative source roots, stable file handles and immutable snapshots in CLI and serve. Keep module discovery unchanged by default. No semantic or manifest queries.

- [ ] Scan a synthetic tree with a module, an orphan file, overlapping roots, exclusions and an escaping symlink. Require one result per eligible path, deterministic relative paths, no out-of-root reads and no traversal expansion when disabled.
- [ ] Add, rename, delete and make a file unreadable between requests. Served inventory must equal fresh inventory after every mutation. Report unreadable inputs as incomplete and reject stale handles after the request.
