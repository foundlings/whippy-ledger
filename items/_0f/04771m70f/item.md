id: 04771m70f
kind: issue
title: Recognize forwarded Result success callbacks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-31T15:26:07Z
evidence: uwskqomnxkvl uwsuyluwkrwn qpnootmunxlx ytqolxwyykwr wxpztuxtsqop pxtxozytkkpw yqlkszvvvtmw tvmkxrsknzky sxlsnxvryktp
---
The pinned ordinary replay misses unnecessary_result_map_or_else diagnostics on written Rust.

Standard Result::map_or_else with temporary forwarding, flat tuple reconstruction and explicit tail returns. Reuse the Option evidence where applicable. Exclude fixes and general data flow.

- [x] Compare the exact Rust 1.100 UI starts against the recorded baseline. Recover unnecessary_result_map_or_else.rs starts 23:5 35:5 87:5 92:5 104:5.
- [x] Compare original driver controls at warn and deny in native and Clippy modes. Check allow, expect, clean versus served edit and reversal. Preserve two earlier starts and the Option controls. Exclude tuple reordering, changed values, side effects, coercion, shadowing and custom receivers. Require zero missing, extra, duplicate, severity or location differences and no stale served results.
- [x] Regenerate coverage, compare the full ordinary replay and run sh scripts/gate.sh. Keep all previous matches with zero indexed extras, duplicates, severity mismatches or failed inputs. The gate exits zero.
