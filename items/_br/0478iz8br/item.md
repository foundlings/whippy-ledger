id: 0478iz8br
kind: issue
title: Recognize unsigned power-of-two expressions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:15:23Z
evidence: ulkkxzkr
---
Ten indexed unsigned power checks are missing. Direct unsigned primitive count_ones method and associated calls and equivalent bitwise syntax, including casts and const MSRV. Exclude macro receivers and expanded operations.

- [ ] Recover nine written expressions in manual_is_power_of_two.rs excluding the macro receiver. Compare at least six original diagnostics including reversed equality, swapped bit operands, a cast and associated syntax with pinned Clippy for ranges, level, message and exact edits with applicability. Reject signed, mismatched operands, wrong constants, macro operators and const MSRV 1.31. Accept const MSRV 1.32.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
