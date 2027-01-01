id: 0478j625m
kind: issue
title: Classify standard Mutex constructor payloads for atomic suggestions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:19:22Z
evidence: ulkkxzkr
---
Sixteen indexed mutex diagnostics are missed. Written local and static standard Mutex::new initializers. Include direct primitive payloads, constants, inferred and ascribed integers, mutable raw pointers. Exclude reassignment and macro arguments.

- [ ] Recover mutex_atomic.rs 7,10,13,20,23,26,30,33,36,40,52,55,64 and mutex_atomic_unfixable.rs 7. Compare original bool, usize, isize, mutable pointer, fixed integers, typed local and static cases with pinned Clippy for lint, full ranges, level, message, MaybeIncorrect replacements and multipart edits. Reject const pointers, floats, 128-bit integers, custom Mutex and lock uses.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
