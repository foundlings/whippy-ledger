id: 0479m1m7q
kind: issue
title: Detect rooted literals passed to PathBuf push
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:52:11Z
evidence: qtztupou
---
path_buf_push_overwrite misses one indexed diagnostic. Written standard PathBuf push with a literal rooted Unix path. Exclude Windows targets, computed arguments and macro expansions.

- [ ] Recover ui/path_buf_push_overwrite.rs line 7. Verify MaybeIncorrect replacement of only the literal including repeated leading separators, raw strings and root alone. Reject relative strings, variables, unrelated push methods and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9816 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
