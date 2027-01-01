id: 0478cmxg9
kind: issue
title: Detect volatile operations on concrete multi-variant enums
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:05:42Z
discovered_from: 0478c1i7j
evidence: oxvrmwux
---
The current worker misses all three indexed enum accesses, including a repr(C) sum type. Only local nongeneric enums with at least two variants, plain fieldless enums without fixed repr and payload enums with or without repr(C). Exclude fixed-repr fieldless, single-variant, generic, transparent, external and unresolved cases. Preserve struct behavior.

- [ ] Recover volatile_composites.rs lines 157, 185 and 195. Match original top-level plain, sum and repr(C) sum access messages, complete spans, levels and absence of edits against the pinned driver. Verify repr(C) and repr(u32) fieldless exclusions plus a single-variant unit enum and custom methods.
- [ ] Compare served edits adding fixed representation to a fieldless enum and reversal with clean scans. Retain the eight prior record controls.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
