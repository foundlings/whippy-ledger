id: 0478xrvet
kind: issue
title: Report discarded Result ok calls
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:56:55Z
evidence: xnryqoyw
---
Four indexed unused_result_ok diagnostics are missing. Written semicolon statements with direct Result receivers. Exclude macro bodies, macro receivers and generated statements.

- [ ] Match both direct indexed parse sites and at least three original sites including unusual whitespace. Require MaybeIncorrect let wildcard replacements. Exclude custom receivers, references, tail values, bindings and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
