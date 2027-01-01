id: 0478h814a
kind: issue
title: Detect written degree and radian conversions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:39:41Z
evidence: rpywsunn
---
Three authored angle conversions and nine indexed sites are missed. Handle float locals, literals and primitive casts times standard explicit PI divided by 180 or times 180 divided by PI. Exclude aliases, arbitrary constant evaluation, macros and overloaded operators.

- [ ] Recover floating_point_rad.rs lines 6,17,19,25,27,29,31,33,35. Compare both directions, casts and literal formatting against pinned Clippy including full spans, level, messages and MachineApplicable edits.
- [ ] Reject E, 90, custom PI, overloaded arithmetic and const MSRV 1.84. Accept const 1.85. Check served edits and reversal against clean scans.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
