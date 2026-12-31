id: 04771pwap
kind: issue
title: Check where clauses before associated type definitions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T15:28:16Z
evidence: xowolwnlxvll tnkpnzmkuxon tsvuqqvtkloq ytqolxwyykwr wxpztuxtsqop pxtxozytkkpw yqlkszvvvtmw tvmkxrsknzky sxlsnxvryktp
---
The rustc catalog lists deprecated_where_clause_location as an untracked default warning.

Written associated type definitions in trait impls in editions 2021 and 2024. Exclude macro expansion, fixes and unstable trait defaults.

- [x] Check original controls with the pinned driver and Whippy. Match rustc 1.100 at the where keyword for single-line and multiline generic associated type definitions in both editions. Exclude trailing where clauses, trait declarations without a value, plain aliases and surrounding impl constraints.
- [x] Compare native and Clippy modes at warn and deny with local allow and expect. Exercise edit and reversal. No missing, extra, repeated, wrong-level or displaced sites in the controls. Served reports equal clean reports before and after each edit.
- [x] Regenerate the lint status and rustc catalog. Run the focused Rust tests, ordinary Clippy replay and sh scripts/gate.sh. Register deprecated_where_clause_location as partial with explicit gaps. Keep all previously matched indexed Clippy sites with no extra sites, level differences or failed inputs. Tests and gate pass.
