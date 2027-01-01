id: 0478k4s45
kind: issue
title: Detect same-source record reconstruction
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:39:02Z
evidence: vymwmzwm
---
Eleven indexed reconstructions are missing. Nonempty matching local struct types rebuilt from a simple owned local with no fields, identical named projections or both. Include borrowed non-Copy locals with matching mutability. Exclude temporaries, references as sources, range desugaring and macros.

- [ ] Recover unnecessary_struct_initialization.rs lines 45,49,58,89,101,124,133. Compare at least five original fixes including base only, full projection, partial update and borrows against pinned Clippy for full spans, level, message and exact MachineApplicable replacements. Reject mixed or swapped fields, distinct record types, live Copy under borrow and mutable borrows of immutable locals.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
