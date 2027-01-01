id: 0478izg1u
kind: issue
title: Detect newline splitting on trimmed strings
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T09:15:31Z
evidence: ulkkxzkr
---
Ten indexed trimmed string splits are missing. Written trim().split(literal) on str, String and deref to str. Exclude macro receivers and arbitrary constant folding.

- [ ] Recover str_split.rs 58,61,63,67,70,72,77,80,82. Compare at least three original diagnoses including LF char, LF string and CRLF with pinned Clippy for ranges, level, message and exact MaybeIncorrect lines() edit. Reject untrimmed receivers, literals, custom methods, other delimiters and variable patterns.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
