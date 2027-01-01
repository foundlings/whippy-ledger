id: 0478x2q0x
kind: issue
title: Suggest powers for suspicious literal XOR
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:42:50Z
evidence: toosztpk
---
Seven indexed suspicious_xor_used_as_pow sites are absent. Written integer literal XOR with decimal right operand. Exclude macro bodies and expansions.

- [ ] Match the six direct indexed sites and at least four original cases including suffixed literals and parentheses. Exclude variable operands, nondecimal exponents and allowed sites. Require MaybeIncorrect edits.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
