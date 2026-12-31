id: 04716h7dy
kind: issue
title: Check redundant branches, blocks and exchanges
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
discovered_from: 04715cpfj
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h7dy` · Reviewed revision `04716h9rr`

## Scope

Whippy has no registered check for `blocks_in_conditions`, `redundant_guards`, `needless_ifs`, `needless_bool_assign`, `unused_unit`, `needless_return_with_question_mark`, `swap_with_temporary`, `block_scrutinee`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Check direct conditions, guards, simple assignments, swaps, tail control flow and written unit types. Include the shared control condition previously missed under unused_braces. Preserve distinct diagnostics on the same expression and exclude changes in evaluation order. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
