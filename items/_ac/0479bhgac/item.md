id: 0479bhgac
kind: issue
title: Detect pointer exposure in format placeholders
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T18:37:16Z
evidence: srtummws
---
pointer_format is untracked. Written standard formatting macros with pointer specifiers and Debug captures of raw pointers, function pointers and nested derived Debug records. Exclude generated macros and general cross-crate Debug analysis.

- [ ] Recover ui/pointer_format.rs lines 42,44,46,48,54,56,59. Match exact placeholder ranges. Reject manual Debug records with pointer fields, ordinary values, escaped braces, unrelated macros, and allowed cases. Bound traversal for recursive types.
- [ ] Compare original positive and negative controls with pinned Clippy for primary spans, messages, severity and suggestions. Verify default silence and served edits and reversals against clean scans. Regenerate catalog and status with limitations. Preserve 9701 matches with zero extras, wrong levels or failed inputs. Pass local and fresh gates.
