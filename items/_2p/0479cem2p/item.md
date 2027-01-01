id: 0479cem2p
kind: issue
title: Check indexing of refutable slice bindings
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T18:56:01Z
evidence: nysxutks
---
index_refutable_slice is untracked. Written if-let slice bindings with standard indexing and type evidence. Exclude generated code and custom Index implementations.

- [ ] Recover all ten indexed if_let_slice_binding sites including both bindings on line 48. Reject non-slices, mutable bindings, indices above the configured limit, variable indices, other binding uses and allowed cases.
- [ ] Compare original positive and negative controls with pinned Clippy for primary spans, messages, severity and suggestions. Verify default silence and served edits and reversals against clean scans. Regenerate catalog and status with limitations. Preserve 9714 matches with zero extras, wrong levels or failed inputs. Pass local and fresh gates.
