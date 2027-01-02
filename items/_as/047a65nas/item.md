id: 047a65nas
kind: issue
title: Generalize implicit hashers in public trait implementations
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T04:42:52Z
evidence: wkntskmu
---
implicit_hasher misses 7 scoped indexed diagnostics. Written exported trait implementations for standard HashMap and HashSet, including singleton tuple wrappers. Exclude generated impls, reexports and general constructor inference.

- [ ] Recover implicit_hasher.rs 15,25,31,49,55,122,129. Compare three two-part edits for generic, tuple and concrete targets. Exclude explicit hashers, private traits and custom collections.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and MaybeIncorrect suggestions. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10002 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
