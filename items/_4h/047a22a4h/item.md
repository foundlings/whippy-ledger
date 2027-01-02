id: 047a22a4h
kind: issue
title: Detect single-use function definitions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T03:19:15Z
evidence: wyxovtvx
---
single_call_fn misses 6 scoped indexed diagnostics. Written private functions, local associated functions and private trait defaults with one resolved path use. Exclude method dispatch, expanded definitions and exported API configuration overrides.

- [ ] Recover single_call_fn.rs 12,14,35,46,92,106. Compare five findings without fixes including captures, closures, trait defaults and local functions. Exclude unused, repeated, exported and required trait functions.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9978 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
