id: 047a9uhex
kind: issue
title: Suggest clone_from through a boxed destination
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T05:58:02Z
evidence: qnrzkswn
---
assigning_clones misses 2 indexed sites. Single dereference of a mutable standard Box parameter with an owned source parameter and explicit Clone::clone_from. Include clone method and Clone::clone(&source). Exclude arbitrary Deref, default implementations, aliases and macros.

- [ ] Recover assigning_clones.rs 210 and 225. Match both Unspecified edits including receiver parentheses or explicit mutable borrow. Keep derived clone quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10015 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
