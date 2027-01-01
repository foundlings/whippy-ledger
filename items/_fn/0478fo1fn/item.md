id: 0478fo1fn
kind: issue
title: Recognize explicit diverging panic branches in redundant else checks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:07:36Z
evidence: pzvntqrz
---
Whippy misses eight indexed redundant_else sites involving panic, match arms and nested branches. The original branch probe also misses six warnings. Only written unshadowed panic calls, ordinary nested blocks, if branches with complete exits and unguarded matches with every arm exiting. Keep current explicit exits. Exclude typed divergence, macro-generated branches and complex suggestion reconstruction. Compare edits on simple one-statement else blocks.

- [ ] Recover redundant_else.rs lines 71,78,85,196,222,231,235,251 and retain all 18 prior matches. Compare driver messages, severity and full ranges for six authored direct, nested, match and chain warnings. Verify MachineApplicable edits on single ordinary expression statements.
- [ ] Reject shadowed panic, a live match arm, an incomplete branch and value-position if. Compare served repair and reversal with clean checks. Run check-redundant-else.py and check-fields-and-exits.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
