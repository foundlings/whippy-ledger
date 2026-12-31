id: 04771m7bg
kind: issue
title: Detect whole-array fills with stable values
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T15:26:07Z
evidence: vmxokvwspmsy nolylxtvyvnu msumrwzrpyty ytqolxwyykwr wxpztuxtsqop pxtxozytkkpw yqlkszvvvtmw tvmkxrsknzky sxlsnxvryktp
---
The pinned ordinary replay misses manual_slice_fill diagnostics on written Rust.

Complete zero-to-length loops over arrays and direct mutable array iteration assigning a literal or stable copyable local. Exclude suggestions, user-defined indexing and arbitrary expression evaluation.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover manual_slice_fill.rs starts 25:5 31:5 36:5 43:5 66:5.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Preserve two earlier starts. Exclude partial ranges, different array lengths, calls, updated and loop-dependent values, non-Clone values and unsupported MSRV. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
