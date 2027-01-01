id: 0478d9d8x
kind: issue
title: Check single binding matches in array lengths
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:18:48Z
evidence: ownkptyz
---
Two indexed single bindings in struct field array lengths and both direct and block-wrapped authored examples are missing. Only written matches in array lengths with one unguarded irrefutable identifier binding. Require binding evidence that excludes constants and unit constructors. Preserve existing behavior outside array lengths. No macro expansion.

- [ ] Recover match_single_binding.rs lines 249 and 257 while retaining the prior 46 matched sites. Match pinned Clippy code, severity, message, full range and MaybeIncorrect replacement for direct and block-wrapped original array lengths using match 4 { n => n + 1 } both as the length itself and as the tail of an explicit block.
- [ ] Exclude guarded, multi-arm, constant and unit-constructor lookalikes. Compare served edits changing the match to a plain length and reversal with clean scans. Run existing pattern controls.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
