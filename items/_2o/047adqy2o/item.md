id: 047adqy2o
kind: issue
title: Delay string literal allocation in Option fallbacks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:17:38Z
evidence: xrtzvzoq
---
or_fun_call misses 2 indexed sites in this scope. Standard Option::unwrap_or with a direct string literal to_string call, including empty literals and chained receivers. Exclude Result, custom methods and other receiver expressions for this extension.

- [ ] Recover unwrap_or.rs 5 and 10. Match all three original HasPlaceholders edits. Keep borrowed literal and custom method quiet.
- [ ] Compare original controls with pinned Clippy for ordered primary spans, messages, levels and suggestions with applicability. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 10035 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
