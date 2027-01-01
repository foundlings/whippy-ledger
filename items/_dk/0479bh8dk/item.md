id: 0479bh8dk
kind: issue
title: Check strict floating point comparisons
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T18:37:08Z
evidence: srtummws
---
float_cmp is untracked. Written f32 and f64 equality and inequality involving scalars, casts, calls, array variables and indexed arrays. Exclude macro output and general constant evaluation.

- [ ] Recover ui/float_cmp.rs lines 71,78,83,104,110,113. Compare scalar HasPlaceholders margin edits and array silence for edits. Reject zero, infinity, paired signum, named constants, all-zero indexed constants, eq helpers, pointers, integer comparisons and allowed cases. Preserve float_cmp_const.
- [ ] Compare original positive and negative controls with pinned Clippy for primary spans, messages, severity and suggestions. Verify default silence and served edits and reversals against clean scans. Regenerate catalog and status with limitations. Preserve 9701 matches with zero extras, wrong levels or failed inputs. Pass local and fresh gates.
