id: 0479mkg32
kind: issue
title: Protect automatic collect edits for grouped receivers and custom join
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T22:03:11Z
discovered_from: 0479m1e98
evidence: qtztupou
---
An empty join can yield an invalid automatic edit when parentheses wrap collect or a custom join consumes a Vec.

- [ ] Compare both parenthesized spans and severity with pinned Clippy. Apply each Whippy fix and verify balanced grouping and valid Rust using the pinned driver on original controls. Document the intentional replacement difference. Reject a by-value custom join on Vec<String>. Retain the direct and raw separator edits. Pass the combined fresh gate.
