id: 0479hf6bb
kind: issue
title: Check wildcard Result error arms that panic
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:38:26Z
evidence: zosluwsl
---
match_wild_err_arm misses 4 indexed diagnostics. Written match expressions on standard Result using unqualified Err and a standard panic macro. Exclude generated matches and arbitrary macro wrappers.

- [ ] Recover ui/match_wild_err_arm.rs lines 23, 30, 37 and 47. Verify wildcard and unused underscore binding names in messages, pattern spans and no edits. Exclude used bindings, qualified patterns, custom Result or panic, non-panic arms, constants and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9770 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
