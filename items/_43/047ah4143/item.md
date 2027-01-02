id: 047ah4143
kind: issue
title: Choose equality or matches for single-value let patterns
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:26:31Z
evidence: zxnuytwl
---
equatable_if_let misses 20 indexed sites in this scope. Written literal, qualified variant, tuple, record, reference and Some patterns. Use resolved PartialEq and pattern adjustments, including nested payloads, and const contexts. Exclude expansions, bindings, wildcard, range, rest, or and slice patterns.

- [ ] Recover all 18 equatable_if_let.rs and two equatable_if_let_const_cmp.rs misses. Compare seven original MachineApplicable edits including derived and manual equality, missing equality, borrowed payload and const cases. Verify excluded shapes stay quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10060 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
