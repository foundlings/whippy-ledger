id: 047a8engh
kind: issue
title: Suggest Option of a reference for borrowed Option signatures
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T05:28:57Z
evidence: rvyuvoko
---
ref_option is untracked, with no indexed controls. Private free functions with one directly written shared standard Option parameter or return, preserving qualified paths and explicit lifetimes. Exclude public API, aliases, multiple affected types, closures, traits and expansions.

- [ ] Match three Unspecified edits on parameter and return types with function primary spans and preserved lifetimes. Exclude mutable references, nested references, public functions and custom Option. Missing evidence must be quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Require both lints partial. Regenerate catalog and status including limitations. Preserve all 10015 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
