id: 0478sdb28
kind: issue
title: Use owned strings for str conversion
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T12:06:56Z
evidence: wwzuvnkq
---
Seven str_to_string sites missing. Standard str method calls and function items where the selected input is a string slice, including local macro receivers. Exclude generated methods and complex coercions.

- [ ] Recover all seven str_to_string.rs sites. Compare at least five original MachineApplicable replacements against pinned Clippy including methods and function items with exact messages, primary ranges and levels. Reject non-string inputs, doubly borrowed mapper inputs, inherent methods and suppressed calls.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
