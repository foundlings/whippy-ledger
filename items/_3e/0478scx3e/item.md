id: 0478scx3e
kind: issue
title: Detect unneeded Peekable bindings
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:06:42Z
evidence: wwzuvnkq
---
Eight unused_peekable sites missing. Standard Peekable local bindings including mutable aliases and function returns. Exclude generated bindings, complex patterns and interprocedural escape analysis.

- [ ] Recover all eight unused_peekable.rs findings. Compare at least five original diagnostics, messages, primary ranges, levels and absence of edits with pinned Clippy. Reject peek, peek_mut, next_if, ownership transfers, mutable escapes, custom lookalikes and suppression.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
