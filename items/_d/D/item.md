id: D
kind: epic
title: Sideload native lints in the Whippy process
parent: 
needs: 
labels: 
owner: 
priority: 2
created: 2027-01-02T07:41:09Z
---
## Proposed design

Run trusted native lint libraries in the Whippy process. One CLI and one served session own discovery, parsing, configuration, diagnostics and caching. A plugin ships as a separately built cdylib for the host target. Scanning never builds the extension or the inspected project. No second linter, background plugin service or mandatory external dependency. Keep built-ins on their existing direct path.

### Distribution and trust

A user-controlled installation manifest pins library identity, platform, digest and enabled rule IDs. Repository configuration can narrow an approved set or configure levels. It cannot authorize code. Verify the exact bytes before loading from a protected immutable location, including a policy for native dependencies. Reject unknown or changed libraries before mapping since initializers can execute immediately. Native code has host privileges and can crash the process. ABI validation provides compatibility, not isolation. Never load untrusted PR artifacts.

Allow one library per rule or many rules per pack. Resolve selection by namespaced rule ID, independent of pack membership. Reject duplicate IDs and collisions with built-ins. Retain the mapping through every callback and destructor. Pin one generation per process and require restart on binary changes in v1. Never return a cached clean result for a requested library that failed admission.

### Stable boundary

Keep a small independent SDK. Pin the stabby ABI generation, target and calling convention. Resolve a checked, versioned whippy_lints_v1 entry point. Compare the exact expected type report before calling the checked entry. Return a frozen descriptor and operation table. Negotiate optional extensions through separately versioned checked exports. Never append fields to a frozen layout. Reject missing required capabilities and unknown majors with a typed diagnostic. Verify an old unchanged library against a newer host before claiming compatibility.

Expose rule descriptors with ID, default level, groups, locality, declared inputs, fact schema and capabilities. Batch callbacks by unit. Use stable borrowed slices and request-scoped opaque handles for text, syntax queries, manifest data and semantic evidence. Keep Rust trait objects, parser nodes, database references, allocator-dependent collections and internal cache types private. Use host-owned output sinks, copy before return and free plugin-owned state via plugin callbacks. Expire handles at snapshot end. Serialize calls per instance initially. Require panic containment inside the SDK and typed failure returns.

### Shared analysis

Reuse the module session and source FactCache for each immutable file snapshot. Serve syntax via batched host views. Combine declared semantic requests with built-in requests through the existing graph and evidence sessions. The existing semantic worker stays separate. Plugins never run a second analyzer. Missing facts produce explicit incomplete coverage.

Host-managed, bounded verdict entries include library digest, rule and schema, host analysis version, normalized options, target, features, cfg, workspace identity and dependency fingerprints. Reuse the existing snapshot and eviction lifecycle. Keep raw findings separate from level and suppression decisions. Recompute on a changed dependency, cancellation, corrupt entry or uncertain identity. Never commit partial results. No writable cache pointer crosses the ABI.

- File rules depend on relative path, bytes and declared auxiliary files or directory membership.
- Crate rules include member inputs and manifest. Escaping paths require wider analysis.
- Manifest rules include graph inputs and target discovery paths.
- Workspace rules default to full scans. Opt into versioned per-file facts and a deterministic join only when complete. Missing facts require a full scan or an explicit failure.

Track host reads. A broader read invalidates narrow results and forces a wider rerun. Require rules with untracked external inputs to disable reuse. Validate file IDs, UTF-8 byte ranges, fix groups, applicability and output limits before routing results through the same level, expectation, baseline, ordering and output paths as built-ins.

### Delivery checks

- [ ] Freeze ABI and run positive and incompatible binary fixtures.
- [ ] Prove single-process execution and selective loading in CLI and serve.
- [ ] Compare clean and incremental results and measure actual parse, query and callback counts.
- [ ] Validate one downstream pilot and account for every remaining registration before deciding on wider migration.

Keep downstream implementation and fixtures in their own repository. No port, release or cutover is authorized by this design.
