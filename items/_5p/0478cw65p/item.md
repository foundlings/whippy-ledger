id: 0478cw65p
kind: issue
title: Recognize write-only local standard collections
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:11:06Z
evidence: ownkptyz
---
Twenty indexed collection_is_never_read sites are missing, including containers only modified via discarded standard calls. Only simple local mut bindings of standard maps, sets, BinaryHeap, Vec, String, LinkedList and VecDeque. Require one or more resolved push, push_front, clear or insert statements and no other access for that binding. Exclude assignments, destructuring, closures, macros, unresolved calls, nested uses and Option.

- [ ] Recover collection_is_never_read.rs lines 21,79,86,140,193,198,203,208,213,218,228,233,239 with no additional sites on this fixture. Match original controls for each supported standard type on code, message, primary range, level and no edits.
- [ ] Exclude no use, read before or after mutation, borrowed arguments, formatting capture, consumed insert result, extension methods, custom collections and closure reads. Verify shadowing by local identity. Compare served insertion and removal of a read with clean scans.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
