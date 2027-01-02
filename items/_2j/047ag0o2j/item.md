id: 047ag0o2j
kind: issue
title: Index omitted pattern equality and test placement diagnostics
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T08:04:08Z
discovered_from: 047afis65
evidence: onrokmsu
---
Two equatable_if_let outputs and one tests_outside_test_module output exclude 21 pinned diagnostics from the reference index because of unmapped ERROR annotations. Only the two exact ERROR messages for matches! and test placement, and auxiliary NOTE handling for their attribution. Include focused importer tests and regenerated references, scan and docs. No lint implementation changes, no fixture-name attribution.

- [ ] Index all 21 primary locations against their pinned stderr lines and columns with the correct lint and no NOTE counted. Unknown ERROR messages remain unmapped. Reject wrong source lines, ambiguity and unmatched counts in negative tests.
- [ ] Compare the regenerated index to the previous one and preserve every previously indexed occurrence. Explain any other changed output individually. Replay newly indexed inputs alongside existing inputs and report actual matches, misses, extras and gaps separately. Pass focused Python tests and both local and fresh-clone gates.
