id: 0479w5909
kind: issue
title: Detect discarded primitive union literals
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T01:18:29Z
evidence: mnuypquy
---
no_effect misses one indexed diagnostic. Same-file union declarations with plain integer fields and literal construction statements. Exclude ambiguous types, destructors, indirect paths and side effects.

- [ ] Recover ui/no_effect.rs line 132. Match signed and unsigned literal controls and reject effectful calls and allowed statements.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9928 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
