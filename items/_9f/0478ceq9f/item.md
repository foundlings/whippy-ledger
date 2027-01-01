id: 0478ceq9f
kind: issue
title: Match the style selector for iter_cloned_collect
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T07:01:30Z
discovered_from: 0478byy0k
evidence: oxvrmwux
---
Whippy still reports iter_cloned_collect with allow(style) and suppresses it with allow(perf), opposite to the pinned driver. Only the iter_cloned_collect declaration and independent selection controls. Preserve detection and replacements.

- [ ] On a slice collected into Vec, compare default, allow(style), allow(perf), deny(style), allow(all) and explicit warn after allow(style) with pinned Clippy. Require silence for allow(style) and allow(all), an error for deny(style) and one warning for each other case.
- [ ] Run the existing slice-vec controls and ensure perf and style controls exercise distinct outcomes.
- [ ] Preserve every prior indexed match with zero extras, wrong levels or failed inputs. Pass local and fresh-clone gates.
