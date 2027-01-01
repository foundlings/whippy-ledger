id: 0479gnhc6
kind: issue
title: Recognize standard NonNull conversions through identity macros
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:22:17Z
evidence: rykyvpvo
---
nonnull_unchecked_on_box_ptr misses 4 indexed diagnostics. Written standard Box::into_raw and NonNull::new_unchecked wrapped in local declarative expression identity macros, including surrounding unsafe blocks. Exclude procedural macros and arbitrary transformations.

- [ ] Recover ui/nonnull_unchecked_on_box_ptr.rs lines 83, 89, 95 and 101. Verify unsafe primary spans and suggestions for wrapped expressions. Reject custom APIs, discarded or transformed expressions, and allowed cases. Preserve existing NonNull controls.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9762 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
