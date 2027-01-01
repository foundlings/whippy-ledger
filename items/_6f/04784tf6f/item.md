id: 04784tf6f
kind: issue
title: Recognize written literal_string_with_formatting_args cases
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T04:26:10Z
evidence: smolpqsq
---
Whippy misses 13 indexed literal_string_with_formatting_args diagnostics. Cover written strings with format specifiers or local captures. Exclude generated strings.

- [ ] Compare Unicode, raw strings, debug formats and shadowing against pinned Clippy including ordered primary spans, levels and edits. Check missing names, escaped braces, positional integers and real format macros.
- [ ] Compare served edits and reversals with clean scans. Recover all 13 indexed sites.
- [ ] Retain all previous indexed matches with zero extras, level errors or failed inputs. Verify the default and fresh-clone gates.
