id: 0478fawb7
kind: issue
title: Keep IO diagnostics when discarded calls also need Child checks
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-01T08:00:31Z
discovered_from: 0478dif5h
evidence: zltqxnrk
---
The first discarded-call candidate hides io_other_error for two standard Error constructors. Only compose the discarded-child and existing system-call candidates independently. Keep existing identity, MSRV and level checks. No new lint or broader flow analysis.

- [ ] Reproduce both missing denied io_other_error findings with python3 scripts/check-system_calls.py. Add a failing focused test proving discarded Error::new(ErrorKind::Other, ...) retains both the type-dependent child candidate and the IO candidate before semantic filtering.
- [ ] Pass that unit test, check-system_calls.py and check-child-branches.py for both profiles, retain all prior indexed matches with no extras, wrong levels or failures, and pass local and fresh gates.
