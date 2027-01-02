id: 0479shegu
kind: issue
title: Check async mutable parameters used only in debug printing
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:03:54Z
evidence: qtuzpwpm
---
needless_pass_by_ref_mut misses 9 scoped indexed diagnostics. Private safe async free functions with plain mutable i32 reference parameters and a single direct standard println debug call. Exclude general async dataflow, captures, arbitrary macros, methods and awaits.

- [ ] Recover ui/needless_pass_by_ref_mut.rs lines 124,129,134,139,144,149,154 and both parameters at 159. Verify exact Unspecified mut deletions for unused and debug-only parameters. Reject writes, forwarding, local mutating macros and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9879 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
