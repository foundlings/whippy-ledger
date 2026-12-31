id: 04771pw72
kind: issue
title: Check omitted ABI strings in extern declarations
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T15:28:16Z
evidence: qvposkpmmyot txztxovupzzz qzqrusvwttur ytqolxwyykwr wxpztuxtsqop pxtxozytkkpw yqlkszvvvtmw tvmkxrsknzky sxlsnxvryktp
---
The rustc catalog lists missing_abi as an untracked default warning.

Written extern functions, function pointer types and unsafe extern blocks in editions 2021 and 2024. Exclude expansion and fixes.

- [x] Check original controls with the pinned driver and Whippy. Match rustc 1.100 at the extern token for all three forms in both editions. Exclude explicit C and system ABIs, ordinary functions, extern crate and source-like strings.
- [x] Compare native and Clippy modes at warn and deny with local allow and expect. Exercise edit and reversal. No missing, extra, repeated, wrong-level or displaced sites in the controls. Served reports equal clean reports before and after each edit.
- [x] Regenerate the lint status and rustc catalog. Run the focused Rust tests, ordinary Clippy replay and sh scripts/gate.sh. Register missing_abi as partial with explicit gaps. Keep all previously matched indexed Clippy sites with no extra sites, level differences or failed inputs. Tests and gate pass.
