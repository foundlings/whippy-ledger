id: 047afim7o
kind: issue
title: Recognize const record constructors moving one input
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:54:11Z
evidence: rznwnqyx
---
missing_const_for_fn misses 1 indexed sites in this scope. Inherent Self record constructors moving the sole plain owned argument directly into a field, shorthand or named. Exclude calls, unused arguments, trait impls, generics and destructuring in this extension.

- [ ] Recover missing_const_for_fn/could_be_const.rs 169. Match public and private MachineApplicable const insertions, excluding runtime clones and discarded vectors.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10045 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
