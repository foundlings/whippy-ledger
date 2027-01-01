id: 0479ddp8h
kind: issue
title: Check manual integer base-two logarithms
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T19:15:54Z
evidence: orvxuwzu
---
manual_ilog2 is untracked in the Clippy catalog. Written integral ilog calls and unsigned fixed-width leading-zero subtraction including local declarative receiver macros. Exclude generated operators and procedural expansions.

- [ ] Recover ui/manual_ilog2.rs lines 8, 9, 11, 45 and 47. Match replacements and applicability. Reject wrong widths, signed subtraction, custom methods, other bases, macro constants and allowed sites. Check the subtraction MSRV threshold separately from ilog.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default silence and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9733 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
