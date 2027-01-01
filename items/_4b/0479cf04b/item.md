id: 0479cf04b
kind: issue
title: Identify redundant safety comments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T18:56:15Z
evidence: nysxutks
---
unnecessary_safety_comment is untracked. Written safe items, statements and tail expressions. Exclude macro expansions and macro definition bodies.

- [ ] Recover the eight non-macro sites in ui/unnecessary_safety_comment.rs and the written site in ui/crashes/ice-15684.rs. Reject documentation examples, ordinary comments, unsafe impls, nested unsafe operations and allowed cases. Document the macro gap.
- [ ] Compare original positive and negative controls with pinned Clippy for primary spans, messages, severity and suggestions. Verify default silence and served edits and reversals against clean scans. Regenerate catalog and status with limitations. Preserve 9714 matches with zero extras, wrong levels or failed inputs. Pass local and fresh gates.
