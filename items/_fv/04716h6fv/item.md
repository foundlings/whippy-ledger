id: 04716h6fv
kind: issue
title: Check filtered, flattened and discarded iterator results
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
discovered_from: 0470trqic
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h6fv` · Reviewed revision `04716h8hx`

## Scope

Whippy has no registered check for `lines_filter_map_ok`, `suspicious_map`, `manual_try_fold`, `result_filter_map`, `manual_flatten`, `inspect_for_each`, `manual_inspect`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Check direct standard iterator, Option and Result chains, including the direct is_ok and unwrap pair. Preserve special-case precedence over manual_filter_map, callback identity and short-circuit semantics. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Match at least one indexed ordinary UI site for each of `lines_filter_map_ok`, `suspicious_map`, `manual_try_fold`, `result_filter_map`, `manual_flatten`, `inspect_for_each`, `manual_inspect`. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
