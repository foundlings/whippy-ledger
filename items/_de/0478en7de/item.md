id: 0478en7de
kind: issue
title: Remove redundant borrows of string literals passed to Path join
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:46:42Z
evidence: pzvntqrz
---
Whippy misses the extra references to a string literal at needless_borrows_for_generic_args.rs:18 and on an original Path::join example. Only single or repeated direct shared borrows of string literals passed to the resolved standard Path::join method. Exclude custom methods, comments between borrow and literal, mutable borrows, macros and generic call inference. Preserve existing temporary String coverage.

- [ ] Recover line 18 without losing prior indexed matches. On authored single and double shared borrows compare pinned code, level, message, complete range and MachineApplicable replacement with the literal, preserving escapes.
- [ ] Verify plain literals and custom join methods are quiet, no duplicate diagnostic for inner borrow, and served fixes and reversal match clean scans. Run check-argument_borrows.py and check-needless-borrows-for-generic-args-temporary.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
