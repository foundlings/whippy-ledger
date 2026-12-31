id: 04716h6pc
kind: issue
title: Check character predicates, slicing and byte traversal
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h6pc` · Reviewed revision `04716h8v7`

## Scope

Whippy has no registered check for `manual_pattern_char_comparison`, `manual_strip`, `to_digit_is_some`, `is_digit_ascii_radix`, `bytes_count_to_len`, `bytes_nth`, `needless_character_iteration`, `no_effect_replace`, `char_indices_as_byte_indices`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Distinguish strings, bytes, characters and patterns for standard methods. Check predicate and receiver identity, supported literal forms, offsets and radix constraints. Exclude unrelated methods and changed receivers. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Match at least one indexed ordinary UI site for each of `manual_pattern_char_comparison`, `to_digit_is_some`, `is_digit_ascii_radix`, `bytes_count_to_len`, `bytes_nth`, `needless_character_iteration`, `no_effect_replace`, `char_indices_as_byte_indices`. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
