id: 047aewnaq
kind: issue
title: Load selected trusted lint libraries inside whippy
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:41:22Z
evidence: qqwuluzy
---
Custom rules need the existing CLI and served lifecycle. Native loader, explicit user trust configuration, rule selection and diagnostic integration. Use synthetic v1 libraries only.

- [ ] Run two independently built libraries together, separately and disabled in CLI and serve. Assert callback PID equals Whippy PID and no extra linter process starts. Compare levels, ordering, spans, fixes and suppression with built-ins enabled.
- [ ] Reject a changed digest before mapping, duplicate IDs, invalid spans and workspace-only trust. Report failures as incomplete. Prove no inspected build script runs.
