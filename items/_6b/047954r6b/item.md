id: 047954r6b
kind: issue
title: Detect uses of local underscore-prefixed items
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T16:27:21Z
evidence: rzyzrqrn
---
used_underscore_items is absent from the registry. Written local functions, constants, statics, unit constructors, variants and methods in ui/used_underscore_items.rs. Exclude macro expansion, external definitions and foreign declarations.

- [ ] Recover all nine indexed sites at lines 28 through 36 and nine original uses with exact spans and no fixes. Exclude double underscores, ordinary names, locals, foreign functions and allowed uses. Register pedantic allow-by-default as partial.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
