id: 0479rom2m
kind: issue
title: Prove large generic Result errors from known fields
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T23:47:06Z
evidence: lxxlvvwl
---
result_large_err misses 4 scoped indexed diagnostics. Written standard Result error types with generic tuple, array, struct and union contents at the default threshold. Exclude configurable thresholds, macros, generic aliases and enums. Do not reinterpret missing layout as an exact size.

- [ ] Recover ui/result_large_err.rs lines 47,114,125,131. Confirm the 128-byte boundary including substituted nested array and union cases. Reject a 127-byte known portion, Box, opaque elements and suppression. No edits.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9872 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
