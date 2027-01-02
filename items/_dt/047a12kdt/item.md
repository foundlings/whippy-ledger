id: 047a12kdt
kind: issue
title: Resolve private ancestor glob imports in nested modules
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T02:59:00Z
evidence: urrykzpn
---
wildcard_imports misses 6 scoped indexed diagnostics. Same-file inline ancestor modules, direct private function calls from one nested module, super chains or absolute crate paths. Exclude reexports, grouped globs, expansions and cross-file resolution.

- [ ] Recover wildcard_imports.rs 217,256,265,275,285,294. Verify three MachineApplicable path replacements for parent, grandparent and crate-qualified imports. Exclude unused, shadowed and test-only imports.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9966 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
