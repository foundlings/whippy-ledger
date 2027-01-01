id: 0479mxm6z
kind: issue
title: Flag debug placeholders in print and write macros
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:10:16Z
evidence: kyulkzrk
---
use_debug misses 3 indexed diagnostics. Written standard print, eprint and write family macros with literal templates. Exclude expanded wrappers and computed templates.

- [ ] Recover ui/use_debug.rs lines 9, 22 and 25. Verify Display impl, two separate captures on one line, alternate and hex debug placeholders. Reject standard Debug impl, escaped braces, Display placeholders, format!, local print and suppression. No fixes.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9821 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
