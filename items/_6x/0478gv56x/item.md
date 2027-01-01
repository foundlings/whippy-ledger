id: 0478gv56x
kind: issue
title: Compare Result map_or on simple Ok arithmetic and ignored errors
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:32:10Z
evidence: xslrxwom
---
Three original and three indexed Result branches have no map_or diagnostic. Only written standard Result path scrutinees, Ok(simple binding) with arithmetic on that binding and an integer literal, and literal fallback via wildcard, Err(_) or if-let else. Include both match orders. Exclude captures, complex patterns, errors used as values, expansion and general inference.

- [ ] Recover option_if_let_else.rs 267,272,277 retaining all five previous sites. Compare the three authored forms with the pinned driver for complete ranges, message, level, exact replacement and MaybeIncorrect applicability.
- [ ] Reject guarded arms, used errors, custom enums, mutable captures and early returns. Verify served fixes and reversals against clean scans and pass check-option-matches.py and check-collect-option-edits.py.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
