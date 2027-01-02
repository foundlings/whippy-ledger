id: 047a6wmg5
kind: issue
title: Preserve lazy zero-argument Option fallback calls
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:58:01Z
evidence: mzltqnop
---
option_if_let_else misses one scoped indexed diagnostic. Written if let Some(binding) on an Option path returning the binding with a single zero-argument local closure fallback. Exclude statementful fallback blocks, Result, complex patterns and generated code.

- [ ] Recover option_if_let_else.rs line 73. Match MaybeIncorrect map_or_else with the closure passed unevaluated. Keep early returns quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10013 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
