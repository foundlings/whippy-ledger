id: 0478a0s51
kind: issue
title: Recognize written needless_type_cast cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T06:12:32Z
evidence: ossmytqw
---
Whippy misses 22 indexed needless_type_cast diagnostics. Written integer locals initialized with unsuffixed literals and explicitly annotated with a primitive integer type. Require resolved local uses all cast to one different representable integer target. Exclude pointers, macro uses, unsafe and generic initializers.

- [ ] Recover at least the pinned needless_type_cast.rs lines 17, 37, 43, 56, 63, 81, 103, 111 and 120. Match four authored warnings, complete annotation spans, levels and machine type replacements. Reject mixed targets, uncast reads, generic calls and out-of-range literals. Do not conflate uses of shadowed locals.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9065 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
