id: 0478dif5h
kind: issue
title: Check incomplete child waits across simple branches
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:24:05Z
evidence: zltqxnrk
---
Whippy misses all four indexed partial-wait cases when it sees a wait elsewhere in the same block. Only simple local standard Command spawn results with direct if branches and explicit returns. Preserve typed Child and spawn identity checks, unknown uses and unconditional exit guards. Exclude loops, closures, aliases and general control-flow analysis.

- [ ] Recover zombie_processes.rs lines 103,113,122,133 and preserve all eight earlier matches. Match four authored cases for early return before wait, missing else and wait in only one explicit arm in each direction. Compare code, full range, severity, all-paths message and absence of edits against Clippy.
- [ ] Verify no warning for both branches waiting, unconditional subsequent wait, opaque transfer, returning a wait result and custom methods. Compare served insertion and removal of the missing wait with clean scans. Run check-system_calls.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
