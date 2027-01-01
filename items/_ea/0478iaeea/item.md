id: 0478iaeea
kind: issue
title: Check public PartialEq derives on simple Eq-capable fields
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:01:29Z
evidence: sqqzosus
---
Three authored derives and twelve indexed simple type cases are missed. Public written structs and enums with unit, primitive Eq, standard String or bare type parameters as direct fields. Include tuple structs, private modules containing public types and existing generic bounds. Exclude associated projections, imported custom derives, expansion and arbitrary trait solving.

- [ ] Recover derive_partial_eq_without_eq.rs 10,69,76,83,87,94,101,115,119,127,131,201. Match three original structs and enums with pinned Clippy for exact PartialEq token ranges, level, message, replacement and MachineApplicable applicability.
- [ ] Reject private types, floats, non_exhaustive, allow, expect, manual PartialEq, existing manual or derived Eq and unknown fields. Verify served fixes and reversals against clean scans. Regenerate partial catalog and status.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
