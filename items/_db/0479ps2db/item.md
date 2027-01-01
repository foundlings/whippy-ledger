id: 0479ps2db
kind: issue
title: Generalize hashers on exported function inputs
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T23:08:17Z
evidence: nrsxlpqo
---
implicit_hasher misses 4 scoped indexed diagnostics. Written top-level public function parameters using standard HashMap or HashSet with omitted hasher. Include borrowed inputs, async functions, generic bounds and matching direct new constructors. Exclude impls, macro expansions and nested functions.

- [ ] Recover ui/implicit_hasher.rs lines 73, 76, 108 and ui/crashes/ice-3717.rs line 7. Require two-part MaybeIncorrect edits and a three-part edit with Default for a matching constructor. Reject explicit hashers, same-named custom types, private functions and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9855 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
