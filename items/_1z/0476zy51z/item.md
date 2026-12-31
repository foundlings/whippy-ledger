id: 0476zy51z
kind: issue
title: Resolve cloned and copied slice iterators collected into Vec
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:52:15Z
evidence: uvkzvwrywxvs svpurxrnqzsw kqrlknzltryz mntyqmlrwmlu rnoqvklsvryx pztunlkzwtrp lnqzpmntolsw vozxpskrvstz
---
The pinned ordinary replay misses iter_cloned_collect diagnostics on written Rust.

Direct iter().cloned() or iter().copied() chains from arrays, slices and Vec to standard Vec with identical element types. Exclude longer adapter chains, arbitrary custom deref and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover iter_cloned_collect.rs starts 7:27 19:24 28:24 32:26 58:33.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Retain the existing Vec case. Check array, slice, nested reference and copied values, differing custom FromIterator element types, HashSet, VecDeque and same-name lookalikes. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
