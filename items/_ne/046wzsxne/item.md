id: 046wzsxne
kind: task
title: Check unchanged packages that hold a grown type or call a newly refused path
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-26T15:43:22Z
evidence: pszowonz zqmvoqwt
---
`--changed` walks only packages with a changed source. Widen it to users of changed types and, after a clippy.toml change, to callers of the added paths.
