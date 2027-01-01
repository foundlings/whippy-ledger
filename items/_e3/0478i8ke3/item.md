id: 0478i8ke3
kind: issue
title: Detect redundant local annotations on concrete calls and literals
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:00:25Z
evidence: sqqzosus
---
Ten original and seventeen indexed annotations have no finding. Written let bindings initialized with direct free, inherent associated or method calls with fixed primitive or non-generic nominal returns, including borrowed method returns. Include primitive associated bounds, suffixed numbers, bool, str and borrowed byte arrays. Exclude expansion, inferred or generic returns, projections, aliases and arbitrary expressions.

- [ ] Match redundant_type_annotations.rs 80,83,86,159,162,165,168,171,174,177,180,183,190,193,196,199,202. Compare all ten authored positives against pinned Clippy for full let ranges, levels, exact message and no edits.
- [ ] Reject generic return inference, unsuffixed numbers, byte slice coercions, arrays of inferred integers, aliases and generated bindings. Verify served annotation removal and reversal against clean scans. Regenerate partial catalog and status.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
