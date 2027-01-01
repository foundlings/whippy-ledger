id: 0478qnt3m
kind: issue
title: Suggest recursive directory creation
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:31:38Z
evidence: knoszzkn
---
Five create_dir cases missing. Direct standard fs::create_dir calls with full, module or bare imports. Exclude aliases, indirect calls and expansions.

- [ ] Recover all five create_dir.rs sites. Compare at least three original findings against pinned Clippy including ordered two-part bare import edits, MaybeIncorrect applicability, messages, levels and primary ranges. Reject custom functions, create_dir_all and allowed calls.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
