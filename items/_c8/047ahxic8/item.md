id: 047ahxic8
kind: issue
title: Distinguish runtime and const stability on resolved methods
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:43:08Z
evidence: umttowny
---
incompatible_msrv misses 4 indexed sites in this scope. Direct written standard method calls under written MSRV overrides. Read stable and rustc_const_stable metadata and respect enabled features. Exclude macro output, indirect calls, test functions and local methods. Preserve existing configured Option behavior.

- [ ] Recover incompatible_msrv.rs lines 22,123,140,177. Compare two original errors without edits for integer isqrt and const Cell get. Keep runtime Cell get, local isqrt and supported override quiet. Run check-version_policy.py.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10081 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
