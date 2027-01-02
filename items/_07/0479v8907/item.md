id: 0479v8907
kind: issue
title: Remove owned conversions on borrowed temporaries
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:59:49Z
evidence: puwzunmu
---
redundant_clone misses 5 scoped indexed diagnostics. Direct shared function arguments borrowing temporary standard CString, OsString, PathBuf, String and owned arrays with redundant conversions. Exclude local dataflow, user-defined conversions, arbitrary receiver chains and macro expansions.

- [ ] Recover ui/unnecessary_to_owned.rs lines 215,217,219,221,223. Verify exact MachineApplicable removals for all five. Reject borrowed receivers, custom methods, by-value consumption and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9917 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
