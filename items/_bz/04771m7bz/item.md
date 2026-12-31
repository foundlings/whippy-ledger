id: 04771m7bz
kind: issue
title: Track constant inputs to repeated Vec pushes
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T15:26:07Z
evidence: ysnqxurmpzvx nutvktunmpnt kqrqpnlrmtzq rqxmpkyqzqot ytqolxwyykwr wxpztuxtsqop pxtxozytkkpw yqlkszvvvtmw tvmkxrsknzky sxlsnxvryktp
---
The pinned ordinary replay misses same_item_push diagnostics on written Rust.

Standard Vec pushes of literals, immutable locals and named integer constants within written range loops. Include local bindings before and inside the loop. Exclude general evaluation and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover same_item_push.rs starts 23:9 30:9 42:9 49:9 58:13.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Keep the literal case and MSRV 1.81 case. Exclude loop-dependent, reassigned and call-derived values, custom push methods and additional effects. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
