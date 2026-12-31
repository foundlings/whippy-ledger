id: 0473b9q4d
kind: issue
title: Trace the first divergent identity-conversion answer on unchanged scans
parent: 046y82w16
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-29T19:05:15Z
discovered_from: 0472ghy94
---
A later 1940-to-1940 pair does not explain the earlier two lost conversion reports or prove the real type-change control.

Isolate the same-file identity-conversion discrepancy at the scanner or worker seam. Preserve test target selection, mode isolation, legitimate identity conversions and real type changes. Keep private input and reports local. Exclude unrelated lint coverage and benchmark speed claims. Exclude changes outside these named cases and unrelated rule expansion.

- [ ] Inspect the source, mode, target, query and answer digests for two unchanged runs and one real type change. Require a reproducible first divergent stage before correction, zero unchanged differences after correction and detection of the real type change. Record the same-input discrepancy and isolate it in a narrow differential Identify which input or stage first differs using actual source digests, query or resolution evidence, and trace whether the error is a false positive or missed warning. Preserve separate failing evidence and add an original regression that exercises the confirmed cause. Require zero failed controls.

- [ ] Inspect the original and changed reports separately, requiring zero unexplained differences. Verify correctness across repeated processes and served edits before landing At least three fresh, warm and cache-disabled runs produce identical full reports for identical input. A genuine conversion change and its reversal match fresh analysis. The original fixture agrees with pinned Clippy on the supported form. The private pair is rerun or matched by the proven source, target and query control. Independently verify that no unrelated sites change in the pinned ordinary and selected comparisons, then pass strict Clippy and the exact fresh-clone edit gate. Require zero failed controls.

- [ ] Run sh scripts/gate.sh locally and in a fresh public clone of the same tree. Both gates exit 0. No previously matched sites lost, no new extras or severity differences.
