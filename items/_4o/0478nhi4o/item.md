id: 0478nhi4o
kind: issue
title: Replace manual empty String construction
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T10:27:18Z
evidence: zkxwtnpw
---
All nine manual_string_new sites are missing. Written empty str literals converted to standard String via to_string, to_owned, into, String or From constructors and TryFrom with unwrap or expect. Exclude expansion and aliases.

- [ ] Recover all nine indexed manual_string_new.rs sites. Compare at least nine original full spans, levels, messages and MachineApplicable String::new() replacements with pinned Clippy, including raw strings, qualified angle syntax and inferred conversions. Reject nonempty strings, custom result types, macro output and unwrapped Result values.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
