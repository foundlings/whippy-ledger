id: 04716h7zo
kind: issue
title: Check macro scopes, assembly operands and C strings
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h7zo` · Reviewed revision `04716hab0`

## Scope

Whippy has no registered check for `pointers_in_nomem_asm_block`, `crate_in_macro_def`, `macro_metavars_in_unsafe`, `manual_c_str_literals`, `strlen_on_c_strings`, `nonstandard_macro_braces`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Inspect written macro invocations and definitions, standard C string APIs and literal assembly operand lists. Compare token kinds, delimiters, expansion context where available, relevant MSRV and standard call identity. Never execute inspected macros. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Match at least one indexed ordinary UI site for each of `pointers_in_nomem_asm_block`, `crate_in_macro_def`. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
