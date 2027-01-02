id: 047a7q77p
kind: issue
title: Suggest explicit unit patterns for inferred wildcard lets
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T05:14:42Z
evidence: tvwpnqkx
---
ignored_unit_patterns is untracked, with no indexed controls. Written untyped let wildcard bindings with a unit initializer or explicit borrow of one. Use resolved unit evidence. Exclude typed lets, function parameters, complex patterns, implicit references and expansions.

- [ ] Match three MachineApplicable wildcard replacements including a function call and a borrowed literal. Keep typed bindings, parameters and integers quiet. Reject absent unit evidence.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Require both lints partial. Regenerate catalog and status including limitations. Preserve all 10015 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
