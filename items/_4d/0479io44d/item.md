id: 0479io44d
kind: issue
title: Check potentially unbounded iterator consumers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:03:29Z
evidence: zoossvok
---
maybe_infinite_iter misses 7 indexed diagnostics. Standard iterator searches and short circuit consumers over open ranges, plus scan, take_while, chain and zip on open ranges or repeat. Exclude macro wrappers and arbitrary user iterator bodies.

- [ ] Recover ui/infinite_iter.rs lines 51, 55, 59, 67, 71, 75 and 79. Check possible iteration warnings without suggestions on find, position, all, any, scan, zip and chain. Reject finite ranges, bounded zip, take, next, unrelated methods and allowed cases. Preserve definite infinite diagnostics with scripts/check-unbounded-adapters.py.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9790 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
