id: 0478pme8r
kind: issue
title: Preserve NonZero through integer conversions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:10:24Z
evidence: zsyoszuk
---
Nine indexed non_zero_suggestions sites are missing. Primitive From calls on standard NonZero get results outside binary operations or as unsigned division and remainder divisors. Exclude macro expansion and arbitrary conversion functions.

- [ ] Recover six non_zero_suggestions.rs and three non_zero_suggestions_unfixable.rs sites. Compare at least six original exact messages, primary ranges, levels and fixes with pinned Clippy. Require MachineApplicable for unsigned divisors and MaybeIncorrect for standalone signed and unsigned conversions. Reject custom get, signed divisors, numerators and addition.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
