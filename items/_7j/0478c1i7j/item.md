id: 0478c1i7j
kind: issue
title: Recognize volatile operations on concrete multi-field records
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T06:53:48Z
evidence: sulokvzs
---
Whippy misses all 14 indexed volatile_composites diagnostics. Standard raw pointer methods, std/core ptr functions and standard NonNull methods acting on concrete repr(C) structs with at least two nonzero primitive integer fields. Exclude other layouts, generic, transparent, SIMD, zero-size and uncertain types, custom APIs and macros.

- [ ] Recover volatile_composites.rs lines 39, 47, 56, 64, 73, 81, 89 and 92. Match eight independent pinned driver diagnostics across the four access forms, including code, level, message, range and absence of edits.
- [ ] Verify silence for scalars, thin pointers, zero-sized, transparent, generic and lookalike types, user functions and custom NonNull. Compare served changes to a primitive type and reversal with clean scans. Preserve all 9109 prior matches, zero extras, wrong levels or failed inputs, pass default and fresh-clone gates.
