id: 0478h7ufu
kind: issue
title: Detect written floating absolute value branches
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:39:34Z
evidence: rpywsunn
---
Two authored absolute value branches and nine indexed sites are missed. Compare zero with typed f32/f64 parameter or direct named field in a two-tail if/else, either order and both signs. Exclude calls, macros, inferred complex types and arbitrary expressions.

- [ ] Recover floating_point_abs.rs lines 5,20,25,30,35,40,45,50,56. Compare both signs and operand orders to pinned Clippy including full spans, level, messages and MachineApplicable replacements.
- [ ] Reject different fields, changed operands, integers, nonzero thresholds, block statements and const MSRV 1.84. Accept const 1.85. Check served edits and reversal against clean scans.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
