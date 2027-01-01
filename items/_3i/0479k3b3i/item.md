id: 0479k3b3i
kind: issue
title: Check collecting formatted values into String
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T21:32:46Z
evidence: ymnvllqy
---
format_collect misses 3 indexed diagnostics. Written map closure with direct standard format macro as final value and collect into String. Exclude wrapper macros and expanded chains.

- [ ] Recover ui/format_collect.rs lines 4, 10 and 26. Verify qualified std::format, nested blocks, statements and inferred and explicit String results without edits. Reject wrapper and local format macros, non-format closures, vector results and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9807 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
