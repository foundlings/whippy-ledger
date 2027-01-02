id: 047ahxa71
kind: issue
title: Read standard library stability for written paths
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:43:00Z
evidence: umttowny
---
incompatible_msrv misses 11 indexed sites in this scope. Resolved direct free calls, aliases, type paths and unit variants with written MSRV overrides. Use sysroot source attributes and exclude local names, test functions, macro expansions and indirect calls. No version table keyed by spelling.

- [ ] Recover incompatible_msrv.rs lines 26,31,38,62,89,100,105,110,128,159,161. Compare five original errors and no edits including aliased sleep, Duration and an enum variant. Keep local repeat_n and supported override quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10081 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
