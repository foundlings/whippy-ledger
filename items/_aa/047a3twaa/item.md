id: 047a3twaa
kind: issue
title: Recognize diverging nested conditions and match arms in let fallbacks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T03:55:11Z
evidence: tnvwqvrn
---
manual_let_else misses 5 scoped indexed diagnostics. Written identity if-let with nested if, else-if and match using proven never expressions. Exclude expanded bodies, unrelated patterns and new rewrite generation.

- [ ] Recover manual_let_else.rs lines 69,100,109,120,131. Compare five deny diagnostics and reject a returning branch and deferred panic in closure. Record any missing placeholder edits separately.
- [ ] Compare original controls with pinned Clippy for start positions, messages and levels. Check explicit allow and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9987 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
