id: 0478di8b5
kind: issue
title: Resolve local atomic fields in mutable collection keys
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:23:58Z
evidence: zltqxnrk
---
Four mut_key.rs sites and four original HashMap and HashSet key controls are missing. Only direct fields of local nongeneric structs containing standard atomic integers, Cell or RefCell in written standard collection keys, including tuple elements. Exclude deeper nesting, pointers, generic structs and unresolved field identities. Preserve direct standard key detection.

- [ ] Recover mut_key.rs at 31:32,31:72,35:5,64:22 and retain all 11 earlier matches. Compare original parameter, return, annotated local and tuple key cases against Clippy including complete ranges, levels, mutable key type messages and no edits.
- [ ] Verify quiet pointer keys, pointer fields, value-only types, plain fields, custom atomic lookalikes and generic-only keys. Match served changes to plain fields and reversal to clean scans. Run check-api_types.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
