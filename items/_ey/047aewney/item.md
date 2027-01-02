id: 047aewney
kind: issue
title: Share Whippy analysis and invalidation with native lints
parent: D
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:41:22Z
---
Separate plugin scans would duplicate work and risk stale diagnostics. Host snapshot API and bounded verdict storage for file, crate, manifest and workspace fixtures. No remote cache or downstream code.

- [ ] Instrument built-in plus two plugin scans. Require one parse per changed file, one request per distinct semantic query and zero unchanged cacheable callbacks on warm repeat.
- [ ] Compare clean and served results after file edits, path changes, manifest, declared external input, plugin, configuration and branch changes. Force eviction and incomplete evidence. Check no stale verdict or cross-plugin collision.
