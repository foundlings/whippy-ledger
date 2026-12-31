id: 04773kf99
kind: issue
title: Diagnose standard Drop constraints and trait objects
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:06:30Z
evidence: zwzskuxquqry xkkotutumsso orxpspzovqko ookqryuzotxr xkxlkmtvmlvt
---
The rustc catalog lists drop_bounds and dyn_drop as untracked.

Resolved standard Drop in free-function generic parameters and where clauses, plus written dyn Drop in borrowed parameters and boxed aliases. Include bare and core or std qualified paths in Rust 2021 and 2024. Exclude inferred bounds, macros, fixes and other item contexts.

- [x] Check original controls with the pinned driver and Whippy. Match both pinned drivers at each trait path for an inline bound, a where clause, a borrowed trait object and a boxed object with Send. Exclude local lookalike traits, impl Drop return types, concrete Drop implementations and non-Drop bounds.
- [x] Compare native and Clippy modes at warn and deny with local allow and expect. Exercise edit and reversal. No missing, extra, repeated, wrong-level or displaced sites in the controls. Served reports equal clean reports before and after each edit.
- [x] Regenerate the lint status and rustc catalog. Run the focused Rust tests, ordinary Clippy replay and sh scripts/gate.sh. Register drop_bounds and dyn_drop as partial with explicit gaps. Keep all previously matched indexed Clippy sites with no extra sites, level differences or failed inputs. Tests and gate pass.
