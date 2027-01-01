id: 0478byy0k
kind: issue
title: Correct needless_collect defaults and group membership
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T06:52:18Z
discovered_from: 0478b3z11
evidence: sulokvzs
---
The pinned driver emits no needless_collect warning by default or with clippy::all. Whippy emits one for both on a direct Vec length control. Only needless_collect level and group settings plus the differential controls for that lint. No consumer or suggestion changes.

- [ ] On the same authored collect-to-Vec length program compare Whippy Clippy mode against the pinned driver for default, all, nursery, explicit allow, warn and deny. Require zero warnings for default, all and allow, one warning for nursery and warn and one error for deny.
- [ ] Preserve the existing explicit immediate and argument consumer comparisons, no new indexed misses, extras, failed inputs or wrong levels, pass local and fresh-clone gates.
