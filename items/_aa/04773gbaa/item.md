id: 04773gbaa
kind: issue
title: Check footnotes across written documentation attributes
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:04:06Z
evidence: quqxyvsorunq vxkkrmvzylvm xmtqvnqmsvyn ozupvumkmmlw xkxlkmtvmlvt
---
The pinned ordinary replay misses doc_suspicious_footnotes diagnostics on written Rust.

Direct raw doc attributes and source-mapped references in cooked doc strings with newline and backslash escapes. Collect definitions across fragments. Exclude conditional docs, expansion, unsupported escapes and fixes.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover doc_suspicious_footnotes.rs starts 39:13 56:13 91:9.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Retain eight previous sites. Exclude references defined in another attribute or after escaped newlines, escaped labels, oversized numeric labels and code spans. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
