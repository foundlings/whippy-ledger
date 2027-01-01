id: 0478qnzgb
kind: issue
title: Recognize decimal masks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T11:31:44Z
evidence: knoszzkn
---
Seven decimal_literal_representation sites missing. Written decimal integer expressions under the default threshold configuration. Exclude expansions and custom thresholds.

- [ ] Recover all seven decimal_literal_representation.rs sites. Compare at least five original MaybeIncorrect replacements including grouping, suffixed and unsuffixed values, messages, levels and primary ranges with pinned Clippy. Reject small values, already hexadecimal literals, near misses and allowed values.
- [ ] Match served edits and reversals against clean scans. Regenerate status and catalog with gaps. Preserve prior indexed matches with zero extras, wrong levels or failures. Pass local and fresh-clone gates.
