id: 047afis65
kind: issue
title: Detect immediate queries through Vec wrappers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:54:17Z
evidence: rznwnqyx
---
needless_collect misses 2 indexed sites in this scope. Immediate is_empty and contains on Iterator collect through a Vec deref wrapper with equal iterator items and standard consumers. Include direct edits for these query forms. Exclude unrelated methods, length and index expansion and indirect bindings.

- [ ] Recover needless_collect.rs 77 and 79. Match both MachineApplicable replacements including reference depth. Keep capacity quiet and preserve existing iterator effect guards.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10045 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
