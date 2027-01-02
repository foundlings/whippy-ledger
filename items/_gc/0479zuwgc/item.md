id: 0479zuwgc
kind: issue
title: Simplify negated predicate pairs with a negated boolean
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T02:34:06Z
evidence: uzyyrrpo
---
nonminimal_bool misses 2 scoped indexed diagnostics. Written negated conjunctions and disjunctions with is_some() and a negated bool name. Exclude macros and arbitrary formulas.

- [ ] Recover nonminimal_bool_methods.rs 20,22. Match two Option inversions and a custom method negation with Unspecified applicability. Leave the unnegated control quiet.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9961 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
