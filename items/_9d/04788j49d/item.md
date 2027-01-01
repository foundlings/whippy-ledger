id: 04788j49d
kind: issue
title: Restore exhaustive tuple conversion test doubles
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:42:24Z
discovered_from: 04787xrf3
evidence: wvwopquw nywnvoms
---
The new TupleArrayConversion evidence variant breaks exhaustive test doubles in resolved rules. The arithmetic test double also lists the older variants.

- [ ] Reproduce E0004 for TupleArrayConversion before repair. Explicitly map that query to unavailable in all three unsupported evidence fixtures. Compile and run the option_transform, forget_non_drop and arithmetic_side_effects tests, with no wildcard match or removed assertion.
