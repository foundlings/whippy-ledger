id: 0479fko6h
kind: issue
title: Check small boxed function returns
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T20:00:48Z
evidence: zqqosnns
---
unnecessary_box_returns misses 5 indexed diagnostics. Written standard Box returns on private free functions, trait declarations and inherent methods with known small payload layouts. Exclude arbitrary aliases and custom thresholds.

- [ ] Recover ui/unnecessary_box_returns.rs lines [5, 19, 28, 35, 86]. Compare Unspecified replacements, including generic Vec, scalar and local unit-like payloads. Reject exported APIs, trait impls, closures, names containing box, unknown sizes, unsized, large and shadow types.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9752 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
