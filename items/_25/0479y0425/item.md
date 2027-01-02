id: 0479y0425
kind: issue
title: Detect unused range parameters with dynamic upper bounds
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T01:56:19Z
evidence: opmwsrpw
---
map_with_unused_argument_over_ranges misses 8 scoped indexed diagnostics. Written integer lower bounds with literal, local, zero-argument call, shift or written macro upper bounds and wildcard or unused named closure parameters. Limit edits to direct lazy calls. Exclude arbitrary arithmetic, other iterator adaptors and expansion.

- [ ] Recover map_with_unused_argument_over_ranges.rs lines 22,40,43,45,47,49,56,95. Check ten original three-part MaybeIncorrect repeat_with and take suggestions including reversed and singleton ranges. Reject used names, variable or negative starts, suppression and pre-1.28 lazy calls.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9941 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
