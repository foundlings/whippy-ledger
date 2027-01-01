id: 0478ia76m
kind: issue
title: Compare standard set membership followed by insertion
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:01:22Z
evidence: sqqzosus
---
Three authored and fifteen indexed standard set pairs are missed. Direct written if conditions on resolved HashSet and BTreeSet, with or without repeated negation. Same binding and value through grouping, borrows and dereferences, then-arm insert after optional read-only access. Exclude expansions, complex control flow and unknown mutations.

- [ ] Recover set_contains_or_insert.rs 10,16,22,27,33,39,45,84,90,96,101,107,113,119,174. Compare three original cases with pinned Clippy for both ordered ranges, level, exact message and no edits.
- [ ] Reject changed receiver or value, else-only inserts, replace, custom methods, clear or intervening mutable calls. Compare served edits and reversal with clean scans. Regenerate partial catalog and status.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
