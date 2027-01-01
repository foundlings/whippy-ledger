id: 04787xrf3
kind: issue
title: Recognize written used_underscore_binding cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:29:56Z
evidence: qkvktxnm
---
Whippy misses 14 indexed used_underscore_binding diagnostics. Written field accesses on local structs in ui/used_underscore_binding.rs. Exclude expansion-only sites and item names.

- [ ] Recover the six complete projection spans at lines 56 through 61 including writes. Match pinned driver ranges, levels, messages and absence of fixes on original controls. Exclude double underscores, PhantomData, foreign fields, unresolved types and allowed definitions. Preserve local assignment behavior.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9051 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
