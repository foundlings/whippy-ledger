id: 0478ejm1u
kind: issue
title: Restore exhaustive arithmetic test evidence after collection queries
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:45:11Z
discovered_from: 0478cw65p
evidence: zltqxnrk
---
The arithmetic test fixture omits CollectionWriteOnly, so its exhaustive Want match no longer compiles. Only the test evidence match in crates/arithmetic-rules/src/tests/arithmetic_side_effects.rs. No production changes or wildcard arms.

- [ ] Reproduce E0004 for CollectionWriteOnly in arithmetic_side_effects.rs on main 965ab3e1 with cargo test --locked -p whippy-arithmetic-rules --lib.
- [ ] List CollectionWriteOnly explicitly as unavailable in the arithmetic fixture, keep the match exhaustive and pass all arithmetic library tests. Run cargo check --locked --workspace --tests with no missing evidence variants and pass local and fresh-clone gates.
