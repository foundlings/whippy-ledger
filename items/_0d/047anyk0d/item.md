id: 047anyk0d
kind: issue
title: Represent cross-file and file-level findings from native rules
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T10:25:49Z
---
The original output row addresses only a byte range in the current Rust file.

Add a checked result operation for snapshot file IDs, whole-file locations, virtual targets and related spans. Leave the existing row layout and ordinary built-in output intact.

- [ ] Return a finding on a different file, a whole-file finding, a virtual finding and a related location with a multibyte edit. Require correct path, location kind, message, severity, related span, applicability and deterministic ordering in CLI and serve, including duplicate messages at distinct sites.
- [ ] Return an unknown target, stale ID, split UTF-8 offset and conflicting edit ranges. Reject each malformed batch, release once, preserve other rules and report incomplete. Existing v1 fixture must remain byte-compatible.
