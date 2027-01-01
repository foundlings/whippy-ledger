id: 0478kwr0t
kind: issue
title: Compare scalars against named float constants
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:54:46Z
evidence: vxmqxzkr
---
Seven scalar equality checks are missing from float_cmp_const.rs. Written scalar f32 and f64 == and != against a resolved constant with a literal initializer. Exclude assertion macros, arrays and arbitrary constant evaluation.

- [ ] Recover float_cmp_const.rs lines 15,18,21,24,28,32,35. Compare six or more originals with pinned Clippy including both widths, arithmetic and cast operands for spans, levels, messages and placeholder edits. Reject zero and infinity comparisons, eq-prefixed functions, local shadowing and ordered comparisons.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
