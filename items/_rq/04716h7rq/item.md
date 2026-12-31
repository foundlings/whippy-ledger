id: 04716h7rq
kind: issue
title: Check unhandled children, input and path operations
parent: C
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T17:38:21Z
evidence: yxqrxnpoornt
---
[Breadth epic #160](https://github.com/foundlings/whippy/issues/160) · Qew `C` · Delivery `04716h7rq` · Reviewed revision `04716ha9o`

## Scope

Whippy has no registered check for `zombie_processes`, `suspicious_command_arg_space`, `read_line_without_trim`, `io_other_error`, `join_absolute_paths`, `path_ends_with_ext`, `manual_main_separator_str`. These lints run by default in the pinned Clippy catalog.

Add a partial check for each named lint using the pinned Rust implementation and directly written inputs. Check direct std::process, io and path calls including simple local uses of returned values. Distinguish platform paths, argument flags, wait operations and trimmed input. Never launch commands from inspected source. Exclude automatic edits, executing inspected projects, general macro expansion, full compiler parity and unrelated rules.

## Acceptance criteria

Compare every check with the pinned Clippy driver using original positives and plausible quiet negatives. Verify the exact lint name, primary start, level and multiplicity. Check suppression and escalation, an edit and reversal with served reports identical to clean scans. Verify upstream decisions and state the limitations per name. Match at least one indexed ordinary UI site for each of `zombie_processes`, `suspicious_command_arg_space`, `read_line_without_trim`, `join_absolute_paths`, `path_ends_with_ext`, `manual_main_separator_str`. Retain all previous selected and broad matches without new extra sites or level differences. Pass the combined local and fresh public gates.

The agreed cases match independently and each check remains marked partial. No inspected packages, build scripts or procedural macros execute.

## Progress

- [ ] Claim the reviewed plan in Qew.
- [ ] Check each pinned decision and record the scope limits.
- [ ] Preserve separate failing and implementation changes.
- [ ] Verify driver controls, edited and reversed inputs and the applicable UI comparisons.
- [ ] Review the linked PR and individual evidence.
- [ ] Land changes and verify local and public gates.
- [ ] Check the completed item and public evidence.
