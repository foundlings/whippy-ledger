id: 04775iygm
kind: issue
title: Check written integer ceiling division with a shared divisor reference
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:46:28Z
evidence: uqzknmtvwtzt zpmstmyrvpyu zlmouqolklsp rnqxqnmnxvsl
---
The pinned ordinary replay misses manual_div_ceil diagnostics on written Rust.

One shared reference to a primitive unsigned integer divisor. Preserve exact local identity, existing guards and signed feature handling. Exclude nested references, inferred coercions, expansion and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover manual_div_ceil.rs starts 114:13.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Keep prior findings. Exclude different divisor bindings, noninteger references and unsupported signed cases. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
