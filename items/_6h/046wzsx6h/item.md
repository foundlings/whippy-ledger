id: 046wzsx6h
kind: task
title: Bring a changed-files scan under 60 s user CPU and 4 GB
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2026-12-26T15:43:22Z
---
Measured on a union of 356 changed paths: about 100 s user CPU and 5.5 GiB peak. Profile with `WHIPPY_TRACE=1`. Largest costs outside the questions themselves: finding files in the crate graph and resolving configured paths.
