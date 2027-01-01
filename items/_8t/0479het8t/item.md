id: 0479het8t
kind: issue
title: Check large Copy arguments passed by value
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:38:13Z
evidence: zosluwsl
---
large_types_passed_by_value misses 8 indexed diagnostics. Written immutable parameters of private functions, inherent methods and private trait declarations. Use resolved Copy and known layout with the default limit. Exclude custom limits, general expansions and indirect exports.

- [ ] Recover ui/large_types_passed_by_value.rs lines 20, 26, 33, 35, both parameters at 37, 64 and 69. Verify byte counts and MaybeIncorrect reference edits, including the boundary. Reject non-Copy types, mutable and self parameters, references, exports, trait implementations, inline(always), and allowed cases.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9770 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
