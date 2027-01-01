id: 0478yi8f8
kind: issue
title: Check inline annotations on exported callables
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:12:18Z
evidence: xtkztolo
---
Seven indexed missing_inline_in_public_items diagnostics are absent. Written functions, provided trait methods and impls on local types. Exclude generated methods and foreign trait reachability.

- [ ] Match all seven indexed cases and at least four originals including trait defaults, trait implementations and inherent methods. Exclude hidden owners, required methods, inline attributes, external linkage, procedural macro targets and allowed cases. Require no edits.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
