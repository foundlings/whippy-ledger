id: 0478vogfw
kind: issue
title: Require explanatory assertion messages
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T13:14:06Z
evidence: mlvyoluu
---
The six standard assertion macros lack missing_assert_message checks. Written direct assertion and debug assertion invocations outside test scopes. Exclude generated invocations and custom wrappers.

- [ ] Match all sixteen missing_assert_message.rs sites for each of editions 2015 and 2021 against live Clippy separately from the index. Match six original positives with exact ranges, levels, messages and no edits. Reject supplied messages, lookalikes and test scopes. Cover nested arguments and trailing commas.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
