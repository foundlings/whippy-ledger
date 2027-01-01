id: 0478zcqg3
kind: issue
title: Check empty standard Drop implementations
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:29:30Z
evidence: uzkownuw
---
Two indexed empty_drop sites are missing. Written standard Drop implementations with a single method and empty body or empty tail blocks. Exclude generated implementations.

- [ ] Match both indexed sites and at least two originals with MaybeIncorrect deletion edits. Reject custom traits, side effects, nonempty blocks and allowed implementations.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
