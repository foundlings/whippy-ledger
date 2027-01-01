id: 0479ed030
kind: issue
title: Check let bindings followed by conditional assignment
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T19:35:55Z
evidence: yuxoqpnp
---
useless_let_if_seq misses 6 indexed diagnostics. Adjacent written let and if statements with primitive scalar bindings, including generated condition or value expressions from local declarative macros. Exclude generated statements and general custom-type freeze analysis.

- [ ] Recover ui/let_if_seq.rs lines 65, 72, 82, 113, 132 and 151. Check HasPlaceholders edits including mutability, both branches, prior effects and defaults. Reject repeated target uses, shadowing, interior mutation, missing assignments and allowed cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9743 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
