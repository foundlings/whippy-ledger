id: 047904xdk
kind: issue
title: Suggest find_map on filter_map followed by next
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T14:45:22Z
evidence: tuqrvkru
---
Four indexed filter_map_next uses are missing. Direct written Iterator chains on MSRV 1.30 and later. Exclude generated chains.

- [ ] Match indexed lines 6,11,25,45 and two originals including multiline closures with MachineApplicable find_map edits. Exclude pre-1.30, custom methods and allowed calls.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
