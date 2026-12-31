id: 046y1xsns
kind: issue
title: Compare arithmetic_side_effects spans in local and external macro calls
parent: 046y82veb
needs: 
labels: 
owner: 
priority: 3
created: 2026-12-27T04:21:37Z
evidence: tnlmrxny utyqmvxu znosmurv ylrrqtkm
---
The 131 matched arithmetic sites do not exercise expansion provenance for nested addition or a macro argument cast.

Use a local macro invoking another macro with a u32 addition and an argument cast, plus an external declarative equivalent and a constant-only control. Exclude proc macros and unrelated cast rules.

- [ ] Compare both profiles with the pinned driver for these four forms, checking origin, primary start, level and multiplicity after swapping and restoring the argument. Four driver decisions reproduced with zero duplicate sites and identical clean and served output in all three states.
