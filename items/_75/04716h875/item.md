id: 04716h875
kind: issue
title: Check invalid patterns and repeated regular expression construction
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h875` · Reviewed revision `04716harv`

## Scope

Whippy has no registered check for `invalid_regex`, `regex_creation_in_loops`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Check direct constant patterns and construction inside loops on verified regex crate types. Reuse a compatible parser where available. Reject custom constructors, dynamic patterns and loop-dependent expressions. Limit validation to common written patterns and preserve literal offsets. No compilation of inspected dependencies or heavyweight runtime engines. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules. Allow only the MIT OR Apache-2.0 regex-syntax 0.8.12 parser with std and without default Unicode tables in the worker. Do not embed a regex engine. Use the regex dependency only for the synthetic oracle.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Require literal and loop-dependent counterexamples for each constructor tested, a malformed original pattern and an error-free loop with a constant pattern. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
