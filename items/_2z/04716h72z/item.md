id: 04716h72z
kind: issue
title: Check derivable implementations, unit values and names
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h72z` · Reviewed revision `04716h9c9`

## Scope

Whippy has no registered check for `default_constructed_unit_structs`, `derivable_impls`, `serde_api_misuse`, `builtin_type_shadow`, `unsafe_removed_from_name`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Inspect direct Rust item declarations, unit structs, default bodies, Visitor implementations and imports. Match the standard or serde definitions, fields and names. Cover a nontrivial implementation and a similarly named local trait. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules. Use serde only from the already available offline toolchain or a separate original reference package.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Match at least one indexed ordinary UI site for each of `default_constructed_unit_structs`, `derivable_impls`, `serde_api_misuse`, `unsafe_removed_from_name`. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
