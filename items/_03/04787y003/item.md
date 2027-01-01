id: 04787y003
kind: issue
title: Recognize written redundant_else cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:30:05Z
evidence: qkvktxnm
---
Whippy misses 18 indexed redundant_else diagnostics. Plain nested blocks ending in explicit exits in statement-position if expressions. Exclude macro expansion, typed divergence, matches, and suggestion changes.

- [ ] Recover ui/redundant_else.rs line 206. Match pinned primary spans, messages and levels for nested return, break and continue. Reject fallthrough, async blocks, closures, labeled break targets and expression contexts. Record suggestion differences.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9051 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
