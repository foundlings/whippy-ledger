id: 047ab6kf3
kind: issue
title: Detect written dbg calls in standard print arguments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T06:25:30Z
evidence: owlvrlqv
---
dbg_macro misses 2 indexed sites. Single simple identifier passed to standard dbg or std::dbg as a direct argument to print, println, eprint or eprintln. Exclude generated calls, arbitrary expressions and custom dbg macros.

- [ ] Recover dbg_macro/dbg_macro.rs 114 and 117. Compare four original calls including std::dbg with MachineApplicable replacement by the argument. Keep local shadow quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10021 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
