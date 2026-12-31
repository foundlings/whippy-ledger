id: 04771m7ek
kind: issue
title: Recognize redundant string byte access inside formatting arguments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T15:26:07Z
evidence: prtulwukoszw zkxxnqxkvqux kpsklowpvmqs rxuoxnxtrnlt ytqolxwyykwr wxpztuxtsqop pxtxozytkkpw yqlkszvvvtmw tvmkxrsknzky sxlsnxvryktp
---
The pinned ordinary replay misses needless_as_bytes diagnostics on written Rust.

String and str as_bytes or bytes with len or is_empty including written arguments of standard println. Exclude general macro expansion and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover needless_as_bytes.rs starts 20:30 26:30 34:30 37:8 40:30.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Preserve three earlier starts. Match the pinned String extension trait bytes case at 37:8 and an independent equivalent without suggesting a fix. Exclude custom receiver types, trait-object receivers, shadowed printing macros, byte consumers and strings with source-like text. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
