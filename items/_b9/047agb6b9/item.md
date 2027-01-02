id: 047agb6b9
kind: issue
title: Connect eight independent lint checks to the combined gate
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:10:16Z
discovered_from: 047ag0o2j
evidence: onrokmsu
---
The verification route test reports eight missing registered Clippy controls on main. Only get_unwrap, ignored_unit_patterns, inline_modules, missing_assert_message, ref_option, std_instead_of_alloc, std_instead_of_core and with_capacity_zero. Wire existing independent scripts to the route inventory and combined gate. Keep the default gate unchanged.

- [ ] Reproduce all eight missing routes before wiring. Verify exact registration, matching declared lint and one scheduled invocation per script. Preserve rejection of missing, stale and unscheduled controls.
- [ ] Run all eight driver controls, full Python unittest discovery, and local and fresh-clone default gates. No Rust implementation or coverage label changes.
