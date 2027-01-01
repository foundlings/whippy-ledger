id: 0479p31e6
kind: issue
title: Detect temporary lock guards in match scrutinees
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:54:16Z
evidence: vutqoyms
---
significant_drop_in_scrutinee misses 13 scoped indexed diagnostics. Written match expressions with scalar method results on unwrapped standard Mutex or RwLock guards, including field receivers, tuple elements and comparison operands. Exclude wrappers, borrowed results, macros and other control flow.

- [ ] Recover 13 indexed occurrences on lines 54,236,246,257 twice,310,318,337 twice,350 twice,648,829. Require distinct diagnostics for both operands and exact two-part MaybeIncorrect suggestions. Reject named guards, borrowed results, direct guards and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9840 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
