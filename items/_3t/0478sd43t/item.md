id: 0478sd43t
kind: issue
title: Replace empty iterator construction
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:06:49Z
evidence: wwzuvnkq
---
Seven iter_on_empty_collections sites missing. Empty array and standard None iterator methods in written calls and written assert_eq arguments, including chain. Exclude generated code and arbitrary generic constraints.

- [ ] Recover all seven iter_on_empty_collections.rs sites. Match at least six original MaybeIncorrect replacements, primary ranges, messages and levels with pinned Clippy. Reject nonempty arrays, custom None, branch unification, concrete map_or arguments and generated macro calls.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
