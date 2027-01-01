id: 0478x338i
kind: issue
title: Report anonymous types in public parameters
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:43:03Z
evidence: toosztpk
---
Six indexed impl_trait_in_params sites are absent. Public free functions and inherent methods with direct impl Trait parameters, default configuration. Exclude nested generic bindings, generated code and trait declarations.

- [ ] Match four direct indexed sites and four originals including an existing generic parameter. Exclude private, restricted, test, trait and return-only uses. Require HasPlaceholders edits.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
