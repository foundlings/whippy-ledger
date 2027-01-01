id: 0479a3m65
kind: issue
title: Detect iterator calls on singleton collections
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T18:08:46Z
evidence: xnvsmvos
---
iter_on_single_items is untracked. Written single element arrays and standard Some receivers in unconstrained statements and next chains including standard assert_eq arguments. Exclude arbitrary macro expansions and general argument unification.

- [ ] Recover ui/iter_on_single_items.rs lines 5,7,9,11,13,15. Compare original iter, iter_mut and into_iter method spans and MaybeIncorrect once replacements. Reject custom Some, empty and multi-element arrays, unrelated methods, typed assignments, branches and allowed cases. Retain empty collection controls.
- [ ] Compare original positives and negatives with pinned Clippy for primary spans, messages, multiplicity and levels. Verify default silence and served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve all 9689 matches with zero extras, failed inputs or wrong levels. Pass local and fresh gates.
