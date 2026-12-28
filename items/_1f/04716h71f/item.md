id: 04716h71f
kind: issue
title: Check operator implementations and method identity
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h71f` · Reviewed revision `04716h9ap`

## Scope

Whippy has no registered check for `suspicious_arithmetic_impl`, `suspicious_op_assign_impl`, `impl_hash_borrow_with_str_and_bytes`, `should_implement_trait`, `type_id_on_box`, `confusing_method_to_numeric_cast`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Check direct implementations, method names with compatible signatures, and written conversions. Verify trait, operand and container identity. Keep user traits and incompatible overloads quiet. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Match at least one indexed ordinary UI site for each of `suspicious_arithmetic_impl`, `suspicious_op_assign_impl`, `type_id_on_box`, `confusing_method_to_numeric_cast`. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
