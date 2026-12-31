id: 0476y9jez
kind: issue
title: Recognize full collection drains discarded as statements
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:18:04Z
evidence: ymyltnkumxun twzqukxmowwv puslrtltsmso wrvnylykouzw nwyxossxoypw
---
clear_with_drain is untracked for 15 indexed occurrences.

Direct semicolon statements on resolved standard Vec, VecDeque and String with full ranges, and no-argument BinaryHeap, HashMap and HashSet drains. Include zero lower bounds and a matching receiver len upper bound. Exclude macro expansions, fixes, arbitrary constant evaluation and indirect aliases.

- [x] Compare the targeted 1.100 UI starts with the recorded baseline. Recover all 15 clear_with_drain.rs starts at lines 21 41 58 76 115 135 152 170 209 229 246 264 303 323 343.
- [x] Run original driver comparisons with Whippy in both profiles at warn and deny, including a served repair and reversal. Verify default silence, opt-in levels, all six collections, stored and consumed iterators, partial ranges, another receiver length, custom drain methods, explicit drop and exact unresolved method evidence. Compare original controls with Rust 1.100 at warn and deny in both profiles including suppression and expectation. Require equal clean and served edit and reversal reports.  No missing or additional control diagnostics, duplicates, severity changes or stale results.
- [x] Regenerate coverage, run the full ordinary replay against the prior record and run sh scripts/gate.sh. Retain all prior matches with zero indexed extras, duplicates, failed inputs or wrong levels. The gate exits zero.
