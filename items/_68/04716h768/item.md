id: 04716h768
kind: issue
title: Detect recursive PartialEq::eq with rhs as the parameter
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
---
Six recursion and loop controls pass but the independent Token::eq expression self == rhs loses unconditional_recursion at 3:40.

Limit the comparison to a Token implementation with rhs or other, a direct comparison and std::ptr::eq. Preserve the existing range, spin and recursion fixtures.

- [ ] Run python3 scripts/check-recursive_calls.py with the two parameter names and a nonrecursive body against pinned Clippy in both profiles, editing and reverting the comparison. Exactly one driver-matched recursion warning per recursive method, none on pointer equality, all six prior controls retained and no served differences.
