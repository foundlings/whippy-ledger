id: 04797fw5e
kind: issue
title: Resolve option_env_unwrap inside declarative expression wrappers
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T17:14:41Z
evidence: vxykprpk
---
Whippy misses forwarded option_env! unwrap and expect calls and cannot infer from tokens alone whether the argument is used. A single expression argument forwarded by a locally defined macro_rules wrapper. Exclude procedural macros, nested wrappers and generated receivers.

- [ ] Match two original forwarded calls with exact Clippy panic wording, ranges, levels and no edits. Reject discarded arguments, unrelated macro names, allowed calls and unwrap_or. Change the wrapper definition to discard the same expression then reverse and compare served results to clean.
- [ ] Compare original messages, primary ranges, severity, replacement spans, text and applicability with pinned Clippy. Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
