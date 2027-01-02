id: 047aewn44
kind: issue
title: Freeze a versioned stabby interface for independent lint libraries
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:41:22Z
evidence: mlrtozys
---
Rust trait objects and internal syntax types cannot serve as a stable distribution contract. SDK, ABI definitions, conformance host and two synthetic cdylibs only. No production loader or downstream rules.

- [ ] Build the v1 fixture separately and run its unchanged binary against v1 and additive v1.1 hosts on the same target. Compare byte spans and diagnostic payloads.
- [ ] Reject wrong major, layout and required capability before invoking scan. Exercise owned output release, expired handles and typed errors.
