id: 0479w5i84
kind: issue
title: Report nested breaks in labelled break values
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T01:18:38Z
evidence: mnuypquy
---
diverging_sub_expression misses one indexed diagnostic. Single break statements inside labelled blocks directly supplying a break value. Exclude multiple statements, ordinary loop exits and macro expansions.

- [ ] Recover ui/never_loop.rs line 268. Match both outer and local target controls, excluding plain exits and allowed sites.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9928 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
