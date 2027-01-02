id: 0479u5a2y
kind: issue
title: Remove plain string formatting forwarded through declarative macros
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T00:37:40Z
evidence: uykmpovl
---
useless_format misses 4 scoped indexed diagnostics. Direct format!("{}", function()) arguments forwarded as the expression or block tail of local declarative wrappers. Exclude procedural macros, arbitrary templates and nested wrappers.

- [ ] Recover ui/format.rs lines 148,150,152,154. Check exact MachineApplicable to_string replacements on direct and block tails. Reject discarded inputs, custom format macros, prefixed text, nonstring results and allow attributes.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9910 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
