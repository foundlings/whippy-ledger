id: 04775iy0u
kind: issue
title: Check borrowed dynamic format counts
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:46:28Z
evidence: xtzumzrsqsoy smlksytszuqo rqlpovlopolq rnqxqnmnxvsl
---
The pinned ordinary replay misses useless_borrows_in_formatting diagnostics on written Rust.

Written positional width and precision using dollar indices and implicit star precision for standard formatting macros. Reuse typed Sized and Display or Debug evidence. Exclude expansion, pointer formatting and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover useless_borrows_in_formatting.rs starts 93:32 93:37 97:33 97:38 102:31 103:35.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Keep prior value findings. Exclude ordinary unborrowed counts, unsized values and pointer placeholders. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
