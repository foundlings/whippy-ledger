id: 047aemu81
kind: issue
title: Preserve unsafe blocks in lazy Option edits
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:35:39Z
evidence: koltvoqm
---
or_fun_call misses 2 indexed sites in this scope. Standard Option unwrap_or with a single unsafe block tail call with argument. Exclude raw dereference, literals and statementful blocks.

- [ ] Recover or_fun_call.rs 214 and 217. Match two HasPlaceholders edits preserving unsafe and normalizing outside whitespace. Dereference and literal stay quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10041 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
