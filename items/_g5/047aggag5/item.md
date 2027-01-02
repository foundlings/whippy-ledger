id: 047aggag5
kind: issue
title: Exclude plain borrowed slices from iter_next_slice
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:13:15Z
discovered_from: 047ag0o2j
evidence: onrokmsu
---
The expanded equatable_if_let input exposed two iter_next_slice extras on plain borrowed slices. The pinned driver stays quiet even with that lint explicitly enabled. Direct iter and iter_mut followed by next on plain slice references, preserving supported Vec, array and literal open-range cases. No new lint or reference changes.

- [ ] Reproduce extras at equatable_if_let.rs 93:28 and 101:26. Compare independent i32 and char borrowed slices plus mutable slice, vector, array and open-range controls to the pinned driver for levels, messages and primary locations. Check clean and served edits and reversals.
- [ ] Replay the expanded index. Remove both extras with all earlier matches retained and no new extras, failed inputs or severity changes. Regenerate coverage and pass local and fresh-clone gates.
