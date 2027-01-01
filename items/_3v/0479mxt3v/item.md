id: 0479mxt3v
kind: issue
title: Flag direct file reads into buffers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:10:23Z
evidence: kyulkzrk
---
verbose_file_reads misses 2 indexed diagnostics. Written read_to_end and read_to_string on path receivers resolving to std::fs::File through std::io::Read. Exclude generated and indirect receiver expressions.

- [ ] Recover ui/verbose_file_reads.rs lines 23 and 28. Verify both method messages for aliased File and exclude field access, generic Read, unrelated method, UFCS and suppression. No fixes.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9821 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
