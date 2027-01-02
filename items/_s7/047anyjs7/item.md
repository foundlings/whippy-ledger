id: 047anyjs7
kind: issue
title: Schedule native crate and manifest checks on immutable units
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
evidence: rtnmwvsp mvrmpkzk qqpuuopo xkryusmz
---
File callbacks cannot express crate membership or package graph inputs.

Host unit enumeration, manifests, crate sources and graph-only scheduling. Use offline locked fixtures without build execution. Exclude arbitrary workspace joins.

- [ ] Run independent crate and graph rules on two packages with nested manifests, shared paths, an autodiscovered target and a build sentinel. Require the declared source and manifest sets exactly once per unit, deterministic graph edges, correct file ownership and an untouched sentinel.
- [ ] Mutate one body, member manifest, target path, lockfile, toolchain, features, cfg and Cargo configuration separately. Served results must equal clean results after every edit and reversal. Body-only edits must not rerun graph-only checks or unrelated crate rules. Unknown graph inputs must surface incomplete coverage.
