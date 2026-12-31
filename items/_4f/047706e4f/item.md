id: 047706e4f
kind: issue
title: Check consecutive unary negations against rustc
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:57:04Z
evidence: xtxzysoxmwyy wxsnqnxzwsvn mntyqmlrwmlu rnoqvklsvryx pztunlkzwtrp lnqzpmntolsw vozxpskrvstz
---
The rustc catalog lists double_negations as an untracked default warning.

Written unary minus chains in Rust expressions, including whitespace and comments. Do not expand macros, inspect generated expressions or emit fixes.

- [x] Check original controls with the pinned driver and Whippy. Compare two, three and four consecutive negations with rustc 1.100 at the innermost pair only. Include comments, spaced operators and negatives for subtraction, a single minus, separated parentheses, mixed unary operations and macro boundaries.
- [x] Compare native and Clippy modes at warn and deny with local allow and expect. Exercise edit and reversal. No missing, extra, repeated, wrong-level or displaced sites in the controls. Served reports equal clean reports before and after each edit.
- [x] Regenerate the lint status and rustc catalog. Run the focused Rust tests, ordinary Clippy replay and sh scripts/gate.sh. Register double_negations as partial with explicit gaps. Keep all previously matched indexed Clippy sites with no extra sites, level differences or failed inputs. Tests and gate pass.
