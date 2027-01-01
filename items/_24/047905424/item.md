id: 047905424
kind: issue
title: Replace literal chars any equality with matches
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:45:29Z
evidence: tuqrvkru
---
Five indexed string_lit_chars_any uses are missing. Written literal strings, local binding comparisons in either order and empty wrapper blocks. Exclude generated calls.

- [ ] Match five indexed and three original calls with MachineApplicable matches edits preserving escapes. Exclude self comparison, nonliteral receivers, side effects, constants, old MSRV and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
