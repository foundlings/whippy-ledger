id: 047706edj
kind: issue
title: Check async methods in reachable public traits
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:57:04Z
evidence: kkvmvztnrszv zuywwqquurkp nqwspunrnouz yoqloontxxwu mntyqmlrwmlu rnoqvklsvryx pztunlkzwtrp lnqzpmntolsw vozxpskrvstz
---
The rustc catalog lists async_fn_in_trait as an untracked default warning.

Stable written trait methods at crate root and in directly public inline modules. Require explicit public visibility on the trait and each enclosing module. Exclude re-export reachability, generated items, nightly return-type notation, external modules and fixes.

- [x] Check original controls with the pinned driver and Whippy. Compare required and provided async trait methods and public inline modules at the exact async token against rustc 1.100. Include negatives for private and restricted traits, inaccessible modules, inherent and trait impl methods, synchronous methods and free functions.
- [x] Compare native and Clippy modes at warn and deny with local allow and expect. Exercise edit and reversal. No missing, extra, repeated, wrong-level or displaced sites in the controls. Served reports equal clean reports before and after each edit.
- [x] Regenerate the lint status and rustc catalog. Run the focused Rust tests, ordinary Clippy replay and sh scripts/gate.sh. Register async_fn_in_trait as partial with explicit gaps. Keep all previously matched indexed Clippy sites with no extra sites, level differences or failed inputs. Tests and gate pass.
