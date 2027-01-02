id: 0479rot9f
kind: issue
title: Round excessive decimal precision in standard macro arguments
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T23:47:13Z
evidence: lxxlvvwl
---
excessive_precision misses 3 scoped indexed diagnostics. Written decimal arguments of standard vec! in explicitly typed Vec<f32> or Vec<f64> lets and unsuffixed decimals in standard println! debug arguments. Exclude nested expansions, exponents and custom thresholds.

- [ ] Recover ui/excessive_precision.rs lines 35,62,64. Compare exact MachineApplicable replacements including digit separators for f32 and f64. Reject ordinary precision, the same f32 surplus digits at f64 precision, custom macros and suppression.
- [ ] Compare original controls with pinned Clippy for primary ranges, messages, levels and edits. Check default warnings and served reversals against clean results. Regenerate catalog and status including limitations. Preserve all 9872 indexed matches with no extras, incorrect levels or failed inputs. Pass local and fresh-clone gates.
