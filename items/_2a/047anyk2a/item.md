id: 047anyk2a
kind: issue
title: Preserve per-rule policy and stable native diagnostic identity
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
---
Native output needs stable comparison keys and explicit protection against suppressing non-baselineable findings.

Host-side identity and policy metadata for optional baseline consumers, selectors, groups and expectations. No application-specific baseline format, migration or default suppression.

- [ ] Run two pack rules with different policies through group and individual selectors, allow, deny, forbid and expect. Verify precedence and exact expectation counts including an unfulfilled case. A matching baseline must suppress exactly one eligible finding and never a protected one.
- [ ] Compare keys for equal messages at distinct sites, an unrelated line insertion, a moved source with stable logical owner, a changed construct and a virtual finding. Keep unchanged construct identity across unrelated movement. Distinguish repeated occurrences and changed content. Reject ambiguous matches and incompatible identity versions.
