id: 04773gbbk
kind: issue
title: Check redundant parentheses in written macro arguments and templates
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:04:06Z
evidence: tqkyorpmwrnp uvtlwvqtnkxn xkxlkmtvmlvt
---
The pinned ordinary replay misses double_parens diagnostics on written Rust.

Standard assert_eq arguments and substitution-free expressions in invoked same-file single-arm macro_rules templates. Check only unambiguous invocation identity. Exclude expansion, repeated template syntax, substitution-dependent expressions and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover double_parens.rs starts 64:16 89:16 110:21 112:21 114:44.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Retain eight prior sites. Exclude unused templates, shadowed assertions, ordinary tuples, necessary delimiters and repetition syntax. Check invocation multiplicity against the driver. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
