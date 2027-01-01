id: 0479j839s
kind: issue
title: Check must_use on methods returning Self
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:15:08Z
evidence: zzkstzmp
---
return_self_not_must_use misses 3 indexed diagnostics. Written public inherent methods and public trait declarations on exported types with explicit Self returns. Exclude indirect exports, generated methods and type aliases.

- [ ] Recover ui/return_self_not_must_use.rs lines 8, 20 and 25. Compare owned and borrowed receivers, trait signatures and no replacement. Reject private methods, constructors, reference returns, trait impls, annotated methods and types, and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9801 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
