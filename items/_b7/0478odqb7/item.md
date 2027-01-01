id: 0478odqb7
kind: issue
title: Check single-use collected locals
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T10:45:30Z
evidence: mvnukmnr
---
Sixteen indirect collection uses are missing. Immutable named let followed by a single adjacent len, is_empty, contains or into_iter method use on a standard collection. Include annotated and inferred collection types. Exclude nested control flow, iterator adapters with captures, macros and nonadjacent uses.

- [ ] Recover needless_collect_indirect.rs lines 9,13,17,21,35,66,73,80,87. Match at least seven original cases including four consumer methods, explicit type annotations and inferred elements against pinned Clippy for message, primary range, severity and complete two-part MaybeIncorrect edits. Reject duplicate uses, same-named custom methods, mutable captures and concrete turbofish. Preserve direct controls.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
