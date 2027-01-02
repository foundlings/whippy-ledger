id: 047a30n5c
kind: issue
title: Suggest new for zero-capacity standard constructors
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T03:38:42Z
evidence: rlnkolwl
---
with_capacity_zero is untracked and absent from the indexed sites. Written one-argument literal-zero constructors on eight standard types under worker proof. Exclude macro expansion, constant expressions and comment-bearing edits.

- [ ] Check all nine findings in pinned with_capacity_zero.rs separately from indexed totals. Compare eight machine-applicable new() edits and exclude custom, nonzero, variable, two-argument and suppressed calls.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9985 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
