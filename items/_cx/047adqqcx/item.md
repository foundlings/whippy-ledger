id: 047adqqcx
kind: issue
title: Reuse initialized strings for formatted clone assignments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:17:30Z
evidence: xrtzvzoq
---
assigning_clones misses 4 indexed sites in this scope. Mutable initialized String locals and parameters assigned from standard format! via clone or to_owned in method and trait function forms. Exclude unrelated macros, custom methods and complex destinations.

- [ ] Recover assigning_clones.rs 74, 80, 279 and 285. Match four Unspecified edits with clone_from or clone_into. Plain format assignment and custom macro stay quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10035 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
