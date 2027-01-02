id: 047anyjrt
kind: issue
title: Track auxiliary files and directory membership in native verdicts
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
evidence: xruwqlop wwpstvuu pzmwnrot luxvxwmk
---
Path and source hashes can reuse stale verdicts after an auxiliary file or directory changes.

Host-owned declared relative file and directory reads, shared derived data and file-rule cache keys. Exclude remote access, arbitrary filesystem callbacks and workspace aggregation.

- [ ] Use two rules over identical source, only one depending on a policy file and a directory. Change bytes, add, rename, delete and restore entries. Compare each served scan with clean output. Only dependent callbacks rerun on a new auxiliary identity, unchanged repeats run zero, and a shared derived table is built once per identity.
- [ ] Inject an undeclared read, path escape, unreadable tree and a missing required file. Reject or report incomplete in each case, never publish partial data or retain a clean verdict. Recovery must equal a clean run.
