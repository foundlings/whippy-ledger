id: 04786h3av
kind: issue
title: Recognize written tuple_array_conversions cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:00:23Z
evidence: tzsukzns
---
Whippy misses 13 indexed tuple_array_conversions diagnostics. Written tuple and array conversions through indexing, projections and destructuring in ui/tuple_array_conversions.rs and original controls. Exclude generated expressions, unresolved types and arbitrary dataflow.

- [ ] Match pinned spans, levels, messages and no fixes on direct, borrowed and destructured inputs. Reject reorderings, repeated or mixed inputs, Vec, wrong lengths, coercions and MSRV below 1.71.
- [ ] Recover all 13 written indexed tuple_array_conversions sites, including closure patterns and the final single-use destructuring.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9023 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
