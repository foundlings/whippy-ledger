id: 0470dj4c6
kind: epic
title: Profile Syn extraction and prune ineligible generic borrows
parent: A
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-28T08:07:49Z
---
Measure source extraction independently of inference and eliminate unnecessary work before building borrow facts.

Finish after #462 and #463 demonstrate at least 30 scanner samples per phase and zero lookups on the 100 ineligible calls.
