id: 0478xreg5
kind: issue
title: Check regular file predicates on standard FileType
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:56:39Z
evidence: xnryqoyw
---
Three indexed filetype_is_file sites are missing. Direct written calls on FileType values including negation and chains. Exclude expansions and help notes.

- [ ] Match three indexed sites and three original sites including direct negation and a negated chain. Require no edits. Exclude references, custom types and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
