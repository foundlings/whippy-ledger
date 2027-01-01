id: 04792ij8k
kind: issue
title: Simplify negated comparisons with integer casts
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T15:34:09Z
evidence: mmyumsqx
---
nonminimal_bool misses negated ordered comparisons containing integer casts. Written primitive integer casts with grouped or direct operands in ui/nonminimal_bool_methods.rs. Exclude macro expansions and float comparisons.

- [ ] Recover lines 126,128,130. Compare three original examples including both operators. Reject float order, custom partial ordering and allowed code.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
