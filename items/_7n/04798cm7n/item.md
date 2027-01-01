id: 04798cm7n
kind: issue
title: Stage non-exhaustive record helpers for UI replay
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T17:33:11Z
evidence: klkupqvv
---
The offline UI replay drops non-exhaustive-struct.rs, preventing semantic checks of external fields. Only exact aux-build directives for the non-exhaustive struct helper. Exclude procedural macros, compiling fixtures and general auxiliary discovery.

- [ ] Prove isolated targets, byte-identical helper source, correct manifest and lock, no spillover to neighbors and rejection of mixed replay batches. Run test_ui_scan and replay both importing files. Preserve existing indexed matches and no new extras, failures or severity mismatches. Pass local and fresh-clone gates.
