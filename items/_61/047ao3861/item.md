id: 047ao3861
kind: issue
title: Recognize const integer updates through a mutable reference
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:28:33Z
evidence: qvkwuvsw kqmzvnqw vmxwyoun qrosywtl
---
missing_const_for_fn misses 1 pinned sites at ui/missing_const_for_fn/could_be_const.rs lines [220].

Free functions with a single primitive integer reference and one direct dereference compound addition or subtraction of an integer literal. Check the relevant const MSRV. Exclude overloaded operators, calls and general control flow.

- [ ] Run the original controls against pinned Clippy and Whippy. Match positive signed and unsigned updates with const insertions and exclude overloaded operators, non-const calls and below-threshold MSRV controls. Require identical ordered primary ranges, messages, levels, replacements and applicability. Explicit allow suppresses all. Served edits and reversals equal fresh runs.
- [ ] Regenerate status and catalog and replay pinned UI on the combined tip. Run local and fresh clone gates. All 10108 prior matches retained and all 1 named occurrences recovered with zero extras, wrong levels and failed inputs. Gates pass. Document remaining gaps.
