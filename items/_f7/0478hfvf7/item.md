id: 0478hfvf7
kind: issue
title: Check insufficient length assertions on directly indexed slice parameters
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:44:15Z
evidence: rpywsunn
---
The pinned driver reports seven authored cases and fifteen indexed sites missing from Whippy. Only straight-line bodies using named borrowed slice parameters, a preceding standard assert comparison with len and a literal in either order, assert_eq or debug_assert_eq, and written literal indexes or literal-ended ranges. Exclude expansion, computed indexes, fields, unguarded accesses and general control flow.

- [ ] Recover all 15 missing_asserts_for_indexing.rs sites at lines 30,36,42,48,66,81,97,100,106,131,136,158,163,172,178. Compare original cases with pinned Clippy for ordered primary ranges, severity, message and exact MachineApplicable assertion edits including reversed operands, inclusive and exclusive ends and two slices.
- [ ] Reject sufficient bounds, highest-first, repeated identical index, single access, arrays, shadowed names and separate bindings. Verify edits and reversal via served and clean scans. Regenerate lint status and catalog with partial scope.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
