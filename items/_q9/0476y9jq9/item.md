id: 0476y9jq9
kind: issue
title: Detect raw pointer constness changes with identical pointees
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:18:04Z
evidence: xqwxwknmqurl vnstqmzyprqk yyxkyqtptsly wrvnylykouzw oryuovolzzym nwyxossxoypw
---
ptr_cast_constness is untracked, including direct as casts.

Written as casts between resolved raw pointers to the same pointee with opposite mutability at MSRV 1.65 or newer. Include nested dereferences and generic parameters. Exclude null helpers, macro operands, inferred targets, method forms, erased lifetime comparisons and fixes.

- [x] Compare the targeted 1.100 UI starts with the recorded baseline. Recover ptr_cast_constness.rs starts 11:45 13:23 30:17 34:13 36:13 70:13 72:13.
- [x] Run original driver comparisons with Whippy in both profiles at warn and deny, including a served repair and reversal. Verify default silence, both directions, same mutability, distinct pointees, changed lifetimes, MSRV 1.64, unresolved evidence by exact span and no warnings on external macro inputs. Compare original controls with Rust 1.100 at warn and deny in both profiles including suppression and expectation. Require equal clean and served edit and reversal reports.  No missing or additional control diagnostics, duplicates, severity changes or stale results.
- [x] Regenerate coverage, run the full ordinary replay against the prior record and run sh scripts/gate.sh. Retain all prior matches with zero indexed extras, duplicates, failed inputs or wrong levels. The gate exits zero.
