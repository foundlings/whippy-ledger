id: 0478b3z11
kind: issue
title: Recognize written iter_filter_is_some and iter_filter_is_ok cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T06:34:49Z
evidence: nwlspkkn
---
Whippy misses 22 indexed iter_filter_is_some and iter_filter_is_ok diagnostics. Written Iterator::filter with standard Option or Result items and associated predicates, direct closures or single-expression closure blocks. Include ref patterns. Exclude comments, side effects, custom methods, references as iterator items, following map and macro-generated filter calls.

- [ ] Recover all 10 and 12 respective indexed cases. Compare full messages, ranges, severity, flatten() replacement and HasPlaceholders applicability to pinned Clippy on independent associated function and closure controls for both. Verify no warnings on custom filter methods, map chains, side effects and comments.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9082 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
