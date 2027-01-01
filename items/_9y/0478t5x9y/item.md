id: 0478t5x9y
kind: issue
title: Detect full drains of owned sequences
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:23:02Z
evidence: uunmzrpx
---
Six iter_with_drain sites absent. Owned local Vec and VecDeque full drains, zero starts and matching len endpoints. Exclude generated calls and arbitrary constant evaluation.

- [ ] Recover six iter_with_drain.rs sites and match four original MaybeIncorrect edits, ranges, messages and levels against pinned Clippy. Reject borrowed, partial, inclusive, unrelated length and custom drains.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
