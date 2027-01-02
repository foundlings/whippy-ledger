id: 047anyjwi
kind: issue
title: Combine versioned native file facts into workspace diagnostics
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
evidence: xvzkzxyy otnyozno
---
Cross-file rules need complete inputs and a deterministic join before they can report.

Full workspace callbacks plus optional versioned per-file byte facts and a sorted join over the current inventory. Keep caches bounded. No remote cache or live service.

- [ ] Compare a synthetic definition/use rule using the full scan and the fact join after add, edit, delete, rename and branch reversal. Require identical ordered diagnostics across files. Recompute only changed files on a new identity, none on warm repeat. An incompatible fact version must invalidate all affected facts.
- [ ] Force eviction, cancellation, corrupt data, missing facts and a declined join. Verify full fallback or explicit incomplete status, never partial success. Under test limits of 8 entries and 64 KiB, assert both caps after each insertion and no cross-rule contamination.
