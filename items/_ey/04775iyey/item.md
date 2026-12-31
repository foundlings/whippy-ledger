id: 04775iyey
kind: issue
title: Check emptiness through immutable written initializers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:46:28Z
evidence: zvymyommswvq zlxppxusmunl srmvqkzyxrrt rnqxqnmnxvsl
---
The pinned ordinary replay misses const_is_empty diagnostics on written Rust.

Written string and byte string literals and immutable local chains initialized from them. Preserve use sites when their cfg is active. Exclude array extensions and const blocks. Exclude cfg-dependent initializers, named constants, macro expansion and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover const_is_empty.rs starts 34:8 37:8 60:13 64:13 124:13.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Preserve direct literal findings and exclude mutable, reassigned, conditional and unresolved locals, user methods and named constants. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
