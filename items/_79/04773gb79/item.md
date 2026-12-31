id: 04773gb79
kind: issue
title: Check getters through one standard dereference
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:04:06Z
evidence: tznzwuvnsuzu tnwoltqywpkv ptvksszxpyzq omlvzlulzxrk qmprrpurqmzo xkxlkmtvmlvt
---
The pinned ordinary replay misses misnamed_getters diagnostics on written Rust.

One same-file explicit core or std Deref layer between non-generic records. Check direct and dereferenced fields in resolution order, including mutable access with DerefMut. Exclude aliases, longer chains, expansion and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover misnamed_getters.rs starts 135:5 140:5 146:5 151:5.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Retain 15 prior sites. Exclude matching getters, differing field types and unrelated lookalike traits. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
