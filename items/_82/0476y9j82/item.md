id: 0476y9j82
kind: issue
title: Diagnose method clones of standard reference-counted pointers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:18:04Z
evidence: lrmqpzxqwqqy rqzqtszvqskm usrzsuszkoyz nwyxossxoypw
---
The opt-in clone_on_ref_ptr restriction is untracked across 13 indexed starts.

Written zero-argument clone calls on standard Rc, Arc and both Weak types after peeling references. Include alias imports, unsized values, trait object coercion, cyclic constructors, parenthesized borrows and a declarative macro receiver with a proven type. Exclude expanded method calls, procedural macro execution and fixes.

- [x] Compare the targeted 1.100 UI starts with the recorded baseline. Recover all 13 clone_on_ref_ptr starts at ui/clone_on_ref_ptr.rs lines 9 11 13 15 30 48 61 80 82 84 93 95 97.
- [x] Run original driver comparisons with Whippy in both profiles at warn and deny, including a served repair and reversal. Compare original controls with Rust 1.100 at warn and deny in both profiles, including default silence, allow and expect, standard pointer families, qualified Clone calls, ordinary String, Box, references and custom lookalike types. Verify unresolved evidence by exact span and clean versus served edit and reversal.  No missing or additional control diagnostics, duplicates, severity changes or stale results.
- [x] Regenerate coverage, run the full ordinary replay against the prior record and run sh scripts/gate.sh. Retain all prior matches with zero indexed extras, duplicates, failed inputs or wrong levels. The gate exits zero.
