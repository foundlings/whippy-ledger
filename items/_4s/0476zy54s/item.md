id: 0476zy54s
kind: issue
title: Recognize constant chunk sizes without evaluating inspected code
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:52:15Z
evidence: qmyvluqolxlq tmoomzkvyloz wynvmxrspxzy tlpvunxlqosx mntyqmlrwmlu rnoqvklsvryx pztunlkzwtrp lnqzpmntolsw vozxpskrvstz
---
The pinned ordinary replay misses chunks_exact_to_as_chunks diagnostics on written Rust.

Argument const-evaluability for standard chunks_exact and chunks_exact_mut at MSRV 1.88. Include standalone const parameters, plain literal const and unsafe blocks, standard size_of on u32 and a local const identity function returning a literal const argument. Exclude arbitrary function evaluation and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover chunks_exact_to_as_chunks.rs starts 47:23 49:23 and chunks_exact_to_as_chunks_fixable.rs 22:18 24:18 26:18.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Retain all ten prior starts. Exclude runtime sizes, generic arithmetic N * 2, nonconst lookalikes, incompatible MSRV and if or match unification cases. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
