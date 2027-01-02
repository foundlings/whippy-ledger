id: 0479xce7t
kind: issue
title: Check const eligibility of empty extern functions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T01:43:04Z
evidence: qsmsyknn
---
missing_const_for_fn misses 5 scoped indexed diagnostics. Empty zero-argument C, implicit C, C-unwind, system and system-unwind functions. Exclude foreign declarations, other ABIs and nonempty bodies.

- [ ] Recover could_be_const.rs lines 147,152,212,214,216. Check exact const insertions before unsafe and extern and after visibility. Reject below Rust 1.62 for C and 1.83 for other supported ABIs, declarations, runtime bodies and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9930 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
