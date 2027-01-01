id: 04788xw62
kind: issue
title: Recognize written needless_collect cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T05:50:26Z
evidence: pyxrmwmy
---
Whippy misses 28 indexed needless_collect diagnostics. Direct collect calls used as arguments of functions or methods accepting the standard IntoIterator bound. Exclude indirect uses, macros and ambiguous resolution.

- [ ] Recover ui/needless_collect.rs lines 84, 86, 88 and 90. Match full primary spans, messages, levels, replacement ranges, empty replacements and machine applicability in authored direct calls. Require four machine-applicable removals including method, first, second and third arguments. Reject concrete Vec parameters, a bound on another parameter, shadow traits and custom collect methods.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9058 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
