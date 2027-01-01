id: 0478a0z01
kind: issue
title: Recognize written missing_const_for_fn cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T06:12:39Z
evidence: ossmytqw
---
Whippy misses 33 indexed missing_const_for_fn diagnostics. Written free Rust functions with no inputs and simple integer or unit results, a returned initial literal binding, or a single parameter returned unchanged. Exclude ABI changes, calls, traits, methods, entrypoints, test functions, cfg(test), const generics, complex bounds and macros.

- [ ] Recover could_be_const.rs lines 25, 31, 44 and 50. Match six authored full spans, levels and machine const insertion positions including after visibility and before unsafe. Reject already const, dynamic calls, trait bodies, entrypoint, test functions, const parameters, unsatisfied bounds and MSRV before 1.46.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9065 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
