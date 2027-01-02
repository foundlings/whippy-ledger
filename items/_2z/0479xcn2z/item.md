id: 0479xcn2z
kind: issue
title: Check const eligibility of inherent record constructors
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T01:43:12Z
evidence: qsmsyknn
---
missing_const_for_fn misses 6 scoped indexed diagnostics. Zero-argument inherent Self record constructors with integer or Option None fields and simple generic bounds. Exclude trait impls, method calls and complex bounds.

- [ ] Recover could_be_const.rs lines 13,239,251,257,269,275. Compare exact const insertions with and without visibility. Check Rust 1.60 versus 1.61 trait bounds and relaxed Sized. Reject runtime expressions, trait impls and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9930 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
