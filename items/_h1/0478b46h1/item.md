id: 0478b46h1
kind: issue
title: Recognize written single_char_lifetime_names cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T06:34:56Z
evidence: nwlspkkn
---
Whippy misses 5 indexed single_char_lifetime_names diagnostics. Written lifetime parameters on generic declarations, including structs, impls and functions. Exclude placeholder lifetimes, longer names, lifetime uses, labels and macro expansions.

- [ ] Recover both sites on line 4, both on line 15 and line 38 of single_char_lifetime_names.rs. Match pinned messages, full ranges, levels and absence of edits on authored struct, impl and function declarations. Reject placeholders, longer lifetime names, labels and ordinary uses.
- [ ] Compare served edits and reversal to clean scans. Preserve all 9082 prior indexed matches with zero extras, wrong levels or failed inputs. Pass default and fresh-clone gates.
