id: 0478voodx
kind: issue
title: Flag panics inside Result functions
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:14:13Z
evidence: mlvyoluu
---
Six panic_in_result_fn sites are missing. Written functions and methods returning standard Result, direct panic and assertion calls including closures. Exclude generated functions and secondary notes.

- [ ] Recover all six indexed findings in both panic_in_result_fn fixtures. Verify at least four original function ranges, messages, severity and no edits with pinned Clippy. Reject non-Result, custom Result, todo, unimplemented, unreachable, debug assertions and inline const panic. Require one finding per function.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
