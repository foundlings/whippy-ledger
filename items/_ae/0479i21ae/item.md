id: 0479i21ae
kind: issue
title: Check PathBuf initialization followed by push
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:51:11Z
evidence: ytwytklz
---
pathbuf_init_then_push misses 4 indexed diagnostics. Adjacent written mutable local declarations and plain reassignments followed by a push on the same standard PathBuf. Exclude generated statements and complex destructuring.

- [ ] Recover ui/pathbuf_init_then_push.rs lines 6, 10, 15 and 19. Compare HasPlaceholders replacements including typed declarations, string literals and variable arguments. Reject unrelated receivers, intervening statements, cfg boundaries, custom types and allowed cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9782 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
