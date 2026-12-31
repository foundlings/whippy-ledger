id: 04773kfet
kind: issue
title: Detect comparisons against primitive NaN constants
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T16:06:30Z
evidence: tqpnzslymxlr tvlyxruwrvus mpvurwrzpuvz tsykvlovssop roxyrlnkpuvn zqwsommtkqun xkxlkmtvmlvt
---
The rustc catalog lists invalid_nan_comparisons as untracked.

Resolved f32 and f64 associated NAN constants on either side of written comparison expressions in Rust 2021 and 2024. Include parentheses and direct references. Exclude expansions, f16, f128 and fixes.

- [x] Check original controls with the pinned driver and Whippy. Match both pinned drivers at the full comparison start for all six comparison operators, both operand orders and a reference pair. Exclude deprecated module constants, user constants named NAN, finite values, is_nan calls and comparisons through a local binding.
- [x] Compare native and Clippy modes at warn and deny with local allow and expect. Exercise edit and reversal. No missing, extra, repeated, wrong-level or displaced sites in the controls. Served reports equal clean reports before and after each edit.
- [x] Regenerate the lint status and rustc catalog. Run the focused Rust tests, ordinary Clippy replay and sh scripts/gate.sh. Register invalid_nan_comparisons as partial with explicit gaps. Keep all previously matched indexed Clippy sites with no extra sites, level differences or failed inputs. Tests and gate pass.
