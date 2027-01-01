id: 0479qui3y
kind: issue
title: Tighten temporary mutex guard lifetimes
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T23:30:08Z
evidence: sptnvkmr
---
significant_drop_tightening misses 4 scoped indexed diagnostics. Written local bindings to standard Mutex lock unwrap results followed by direct scalar method uses, unit mutation or repeated dereference copies and a trailing call. Exclude control flow, borrowed results, indirect uses and other guard types.

- [ ] Recover ui/significant_drop_tightening.rs lines 10,105,127,134. Verify exact MaybeIncorrect drop insertions for repeated uses and two-part suggestions for a single method use. Reject explicit drops, end-of-block uses and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9862 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
