id: 0478t5eeo
kind: issue
title: Identify omitted default trait methods
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:22:44Z
evidence: uunmzrpx
---
Eight missing_trait_methods findings absent. Explicit local impls of local traits, standard PartialEq and Ord with scoped MSRV. Exclude generated impls and help text.

- [ ] Recover eight missing_trait_methods.rs findings including three at one location. Compare four or more original diagnostics with pinned Clippy including multiple omissions, complete impl, required-only, suppressed and Ord MSRV controls. Require exact messages, levels, primary ranges and no edits.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
