id: 0473duk1m
kind: task
title: Reject 100 ineligible calls before generic borrow lookup
parent: 0470dj4c6
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-29T19:57:40Z
discovered_from: 0473dor0e
---
Direct generic calls and Command args still collect file facts before rejecting calls without an immutable borrow, and the zero-lookup trace is absent.

In the existing syntax rule, reject direct calls with no immutable reference to a written path before file-wide work. For the Command args form, check its written name and immutable borrowed string-array shape before MSRV or file lookup. Preserve the current name, scope, Copy, type and MSRV guards for candidates. Exclude widening lint coverage, changing diagnostic output, and general-purpose symbol indexing. Exclude changes outside these named cases and unrelated rule expansion.

- [ ] Compare scripts/scan_ui.py JSON and target/release/whippy --lint-status before and after. Require zero report or inventory changes and exit 0 from sh scripts/gate.sh --clippy whippy-syntax-rules. Run python3 scripts/check-argument_borrows.py. Instrument the lookup boundary for 100 ineligible calls, one eligible borrow and one eligible Command args call. Require zero lookups for ineligible calls and unchanged candidate results for both positives. Run the before/after releases against an original locked fixture with repeated ineligible calls and the existing pinned generic-borrow and Command args controls. All complete reports agree for corresponding inputs, including real Copy borrows, rejection of mutable or unrelated arguments, Command lookalikes and the MSRV boundary. Repeated irrelevant calls no longer trigger the rule's expensive lookup. Report three isolated before/after extraction measurements on the same pinned public source and disclose any timing noise. Require zero failed controls.

- [ ] Inspect the original and changed reports separately, requiring zero unexplained differences. Verify the ordinary live replay, regenerated status if needed, focused strict Clippy and the edit gate in a fresh clone of the exact published head. There are no changed primary sites, levels, counts or configuration gaps. Preserve separate failing performance evidence and the implementation as jj changes and land the reviewed PR. Require zero failed controls.

- [ ] Run sh scripts/gate.sh locally and in a fresh public clone of the same tree. Both gates exit 0. No previously matched sites lost, no new extras or severity differences.
