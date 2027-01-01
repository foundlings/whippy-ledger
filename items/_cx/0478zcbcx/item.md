id: 0478zcbcx
kind: issue
title: Check unsafe names in grouped imports
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:29:16Z
evidence: uzkownuw
---
Two same-span unsafe_removed_from_name warnings are missing. Written grouped and nested use trees, preserving direct imports. Exclude generated imports.

- [ ] Match both indexed line 30 diagnostics and at least three original grouped aliases with full import spans. Exclude underscore aliases, retained unsafe names and allowed imports. Require no edits.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
