id: 047954yb7
kind: issue
title: Detect unused underscore bindings without side effects
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T16:27:28Z
evidence: rzyzrqrn
---
no_effect_underscore_binding is absent from the registry. Written single bindings with literal, deferred closure, simple record and in-bounds array literal initialization in ui/no_effect.rs and ui/no_effect_async_fn.rs. Exclude generated expressions, general effect analysis and destructuring.

- [ ] Recover all eight indexed bindings and six original positives including async blocks. Match identifier-only spans without fixes. Exclude later uses, eager calls, drop-bearing records and allowed bindings. Register pedantic allow-by-default as partial.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
