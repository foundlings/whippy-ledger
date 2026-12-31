id: 0476zy560
kind: issue
title: Recognize nontransforming map callbacks with borrowing and early exits
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T14:52:15Z
---
The pinned ordinary replay misses manual_inspect diagnostics on written Rust.

Identity map callbacks with standard empty panic calls, direct return of the original binding beside a borrowing closure, and shared Cell field mutation. Respect Option and Result MSRV 1.76. Exclude general control flow, expansion of custom macros and fixes.

- [ ] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover manual_inspect.rs starts 23:21 31:21 83:41 110:33 122:21 138:46.
- [ ] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Keep all seven earlier starts. Exclude shadowed panic macros, transformed returns, captured moves, nonidentity branches, custom map methods and older Option MSRV. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [ ] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
