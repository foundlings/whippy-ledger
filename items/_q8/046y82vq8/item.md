id: 046y82vq8
kind: issue
title: Honor arithmetic_side_effects exemptions on integer operators and methods
parent: 046y82veb
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-27T06:27:05Z
evidence: rrpxozyy yunmroou ylrrqtkm
---
The 131 pinned locations now match but source_policy still treats configured arithmetic exemptions as unhandled.

Limit the comparison to u32 addition, Add::add, i32 subtraction and a constant expression under the allowed-types setting.

- [ ] Run a pinned driver comparison with no exemption, u32 allowed and the setting removed. Check both profiles and compare against clean runs. Run python3 scripts/check-arithmetic.py. All twelve decisions and levels match, the i32 case is retained, reversal restores the original report and the arithmetic script exits zero.
