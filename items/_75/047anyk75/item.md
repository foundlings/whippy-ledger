id: 047anyk75
kind: issue
title: Deduplicate native semantic requests with built-in analysis
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
evidence: wkzklyzy
---
Independent callbacks cannot currently request typed evidence from the shared semantic worker.

Capability-gated batched type and definition requests using the existing worker and request-scoped handles. No second analyzer, project compilation or procedural macro execution.

- [ ] Ask for the same receiver type and definition from two synthetic rules and a built-in on a locked workspace. Count one request per distinct semantic key and one parse per changed file. Repeat, change a dependency signature and reverse it. Require clean-equivalent results without cross-revision handle reuse.
- [ ] Remove worker evidence, cancel a request and exercise unsupported expansion. Return typed unavailability and incomplete coverage, never cache a clean result. Verify build and macro sentinels remain untouched.
