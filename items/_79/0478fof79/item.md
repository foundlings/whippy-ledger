id: 0478fof79
kind: issue
title: Suggest map_or for two simple Option match forms
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:07:50Z
evidence: pzvntqrz
---
Whippy misses two indexed Option matches and both original length and arithmetic controls. Only unguarded two-arm standard Option matches with Some(binding) then None, literal fallback and direct binding arithmetic or standard String or str length. Limit scrutinees to paths or explicitly written Some calls. Exclude Result, nested patterns, capture analysis and reference adjustments.

- [ ] Recover option_if_let_else.rs 255 and 260 and retain lines 10,59,170. Compare exact span, level, message, replacement and MaybeIncorrect applicability for owned String length, borrowed str length and explicit Some arithmetic against the driver.
- [ ] Keep guards, custom variants, returns, await and mutable captures quiet. Compare served fixes and reversal with clean scans. Run check-collect-option-edits.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
