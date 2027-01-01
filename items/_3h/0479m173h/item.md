id: 0479m173h
kind: issue
title: Suggest filter_map for Option-producing flat_map
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:51:57Z
evidence: qtztupou
---
flat_map_option misses 2 indexed diagnostics. Written Iterator::flat_map with a resolved closure, function, function pointer or Option constructor. Exclude generated chains and unresolved callables.

- [ ] Recover ui/flat_map_option.rs lines 6 and 8. Verify MachineApplicable filter_map at just the method identifier for inline and bound closures, Some, functions and function pointers. Reject borrowed Option, arrays, Result, local flat_map and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9816 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
