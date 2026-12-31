id: 04716h768
kind: issue
title: Detect recursive PartialEq::eq with rhs as the parameter
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: zvmvvzpqwlnm
---
A direct recursive PartialEq comparison was missed when the method operand was named rhs.

- [x] Run python3 scripts/check-recursive_calls.py against pinned Clippy in both profiles. Each spelling matched one warning at 4:5 with the same message. Pointer equality stayed quiet, four served reversals matched clean reports and all six original controls passed.
