id: 0476zy55z
kind: issue
title: Recognize identity forwarding through temporaries and tuples
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:52:15Z
evidence: mnmpnxwxsypo xlxylswuvwvs mnowxsnwuztt sukksmknlwwr mntyqmlrwmlu rnoqvklsvryx pztunlkzwtrp lnqzpmntolsw vozxpskrvstz
---
The pinned ordinary replay misses unnecessary_option_map_or_else diagnostics on written Rust.

Standard Option map_or_else with exact local temporary forwarding, explicit tail returns, tuple destructuring and reconstruction, and resolved standard convert::identity. Exclude general data flow, macro expansion and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover unnecessary_option_map_or_else.rs starts 32:5 43:5 56:19 59:5 64:5 76:5.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Preserve both existing starts. Check typed and untyped closures, tuple component order, changed or shadowed values, side effects, custom identity functions, same-name methods and coercion negatives. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
