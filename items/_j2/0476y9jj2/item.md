id: 0476y9jj2
kind: issue
title: Check unnecessary mutable borrows on typed method receivers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:18:04Z
evidence: tvwuxulwlmyo mszrszpqmouy pqutuopuzwxn qnzkpollzlrz nwyxossxoypw
---
Six unnecessary_mut_passed starts on explicitly typed function parameters are missing.

Same-file unique inherent methods called on simple nominal parameters in the immediate function body, including parenthesized receiver and argument references. Exclude aliases, generic receivers, trait dispatch, cross-file lookup, macro expansion and fixes.

- [x] Compare the targeted 1.100 UI starts with the recorded baseline. Recover unnecessary_mut_passed.rs starts 176:5 181:5 181:32 185:5 185:32 189:25.
- [x] Run original driver comparisons with Whippy in both profiles at warn and deny, including a served repair and reversal. Require both diagnostics on each double case and check parameter shadowing, mutable methods, mutable reference and raw mutable pointer arguments, shared inputs, unrelated receiver types and custom same-name methods. Compare original controls with Rust 1.100 at warn and deny in both profiles including suppression and expectation. Require equal clean and served edit and reversal reports.  No missing or additional control diagnostics, duplicates, severity changes or stale results.
- [x] Regenerate coverage, run the full ordinary replay against the prior record and run sh scripts/gate.sh. Retain all prior matches with zero indexed extras, duplicates, failed inputs or wrong levels. The gate exits zero.
