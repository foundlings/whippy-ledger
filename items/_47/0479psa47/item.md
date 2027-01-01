id: 0479psa47
kind: issue
title: Check omitted fields in manual Debug builders
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T23:08:25Z
evidence: nrsxlpqo
---
missing_fields_in_debug misses 3 scoped indexed diagnostics. Written manual Debug implementations for named structs using debug_struct with direct self-field accesses. Include chained and split builders. Exclude macros and tuple structs.

- [ ] Recover ui/missing_fields_in_debug.rs lines 13, 33, 96. Check one whole-impl diagnostic per incomplete builder with no edits. Reject complete, opaque and non-exhaustive implementations and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9855 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
