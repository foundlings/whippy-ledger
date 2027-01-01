id: 0479m1e98
kind: issue
title: Collect strings directly instead of joining with an empty separator
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:52:04Z
evidence: qtztupou
---
unnecessary_join misses 2 indexed diagnostics. Written collect into Vec<String> followed by join on a literal empty string. Exclude generated chains and computed separators.

- [ ] Recover ui/unnecessary_join.rs lines 10 and 20. Verify MachineApplicable collect::<String>() spanning collect through join, raw and ordinary empty separators, inferred and explicit String. Reject borrowed strings, nonempty separators, standalone join and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9816 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
