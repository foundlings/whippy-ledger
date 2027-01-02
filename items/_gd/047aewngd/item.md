id: 047aewngd
kind: issue
title: Port a downstream lint and inventory remaining independent ports
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:41:22Z
evidence_absent: no-code: This repository delivers the aggregate verification report in evidence/native-pilot.md. Both pilot libraries and their inventory landed downstream under a separate ledger. No downstream code or identifiers belong in this repository.
---
An existing rule suite needs a migration path without a second linter. One file-local pilot in the downstream repository only. Inventory all registrations at the chosen revision. Keep private code, names and fixtures downstream. No bulk migration or cutover.

- [ ] Reconcile inventory with the registered set, assign every entry a locality and port disposition, and link each deferred group to a bounded downstream follow-up.
- [ ] Build the pilot separately. Compare old and new diagnostics on positive, negative and edited fixtures. Run Whippy alone with the library enabled and disabled, verify same PID and warm reuse. Publish only aggregate results.
