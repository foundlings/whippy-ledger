id: 0479yuo2t
kind: issue
title: Remove discard assignments of unit expressions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T02:13:33Z
evidence: qtomluwt
---
let_unit_value misses 2 scoped indexed diagnostics. Direct written underscore assignments to calls, blocks or if expressions with worker-proven unit type. Exclude macro expansion, awaits and general patterns.

- [ ] Recover let_unit.rs lines 211,215. Match four MachineApplicable prefix deletions for match arms, tails, calls and blocks. Reject unit literals, nonunit expressions and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9957 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
