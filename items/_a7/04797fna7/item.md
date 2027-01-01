id: 04797fna7
kind: issue
title: Match option_env_unwrap on directly written macro calls
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T17:14:32Z
evidence: vxykprpk
---
The direct diagnostic differs in wording and omits its primary range. Same-named local declarative macros are missed. Direct unqualified option_env! receiver with unwrap or expect. Include same-named local declarative macros. Exclude qualified names, aliases, stored values, procedural and wrapper macros.

- [ ] Match pinned Clippy on three original positives with exact panic message, primary ranges, warn and deny levels and no suggested edits. Exclude aliases, qualified macros, allowed calls, saved values and unwrap_or. Keep existing unwrap controls passing.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
