id: 047anyjmx
kind: issue
title: Share parsed Rust syntax with independent native rules
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
evidence: kyoorlup uwvunltk nqomltpo nwnovlou vwyvsrnl zpyskltx
---
Attribute JSON alone cannot support structural rules over items, expressions and imports.

Versioned borrowed syntax queries for child traversal, token kind, text and ranges. Use the existing parse cache. No Rust AST objects, allocator ownership or compiler internals cross the ABI.

- [ ] Run independent item and expression visitors plus built-ins on a multibyte fixture with nested modules, comments and raw strings. Require exact ranges, token text and child order against the host tree. Ignore lookalike comments and strings. Observe one host parse per changed file and zero on warm repeat.
- [ ] Exercise malformed input, unknown kinds and expired and foreign node handles. Require explicit unavailable or invalid results, zero cached clean verdicts on missing syntax and refusal beyond a configured 128-node request limit.
