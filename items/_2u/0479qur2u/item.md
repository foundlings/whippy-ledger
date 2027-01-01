id: 0479qur2u
kind: issue
title: Diagnose transmuted unordered structs
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T23:30:16Z
evidence: sptnvkmr
---
transmute_undefined_repr misses 6 scoped indexed diagnostics. Written standard transmute calls between concrete two-field Rust and repr(C) structs or distinct instantiations of the same Rust pair. Include matching reference layers and single-field wrappers. Exclude raw pointers, Box, opaque generic parameters and aggregates beyond pairs.

- [ ] Recover ui/transmute_undefined_repr.rs lines 29,33,42,46,53,57. Check directional and both-undefined messages with original types, no edits. Reject equivalent wrapped types, two ordered structs and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9862 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
