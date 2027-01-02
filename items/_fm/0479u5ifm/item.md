id: 0479u5ifm
kind: issue
title: Replace forwarded small vector literals after checking every use
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:37:48Z
evidence: uykmpovl
---
useless_vec misses 3 scoped indexed diagnostics. Direct vec inputs with small unsuffixed integer lists or repeats in local declarative macros using them as for iterables or iter receivers. Exclude procedural macros, arbitrary element types and configured stack thresholds.

- [ ] Recover ui/useless_vec.rs both sites at 154 and line 213. Check exact MachineApplicable array edits, one warning for repeated shared uses and separate same-line inputs. Reject mixed Vec-consuming uses, ignored arguments, custom vec macros and allow attributes.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9910 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
