id: 04788y3ds
kind: issue
title: Recognize written option_if_let_else cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:50:33Z
evidence: pyxrmwmy
---
Whippy misses 29 indexed option_if_let_else diagnostics. Written if let Some(binding) on resolved standard Option values, with noncapturing tuple and arithmetic bodies and literal or tuple fallbacks. Exclude matches, Result, ref adjustments and expansion-only bodies.

- [ ] Recover ui/option_if_let_else.rs lines 10 and 59. Match full ranges, messages, levels and exact MaybeIncorrect map_or replacements on authored tuple and arithmetic controls. Reject user-defined Some, else-if, const contexts, complex patterns, control flow, unsupported captures and incompatible coercions.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9058 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
