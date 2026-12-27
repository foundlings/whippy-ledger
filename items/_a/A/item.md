id: A
kind: epic
title: Build a fast independent Rust linter without compiling inspected projects
parent: 
needs: 
labels: 
owner: 
priority: 1
created: 2026-12-27T06:26:25Z
---
Give any Rust project fast, useful diagnostics with no project compilation or execution of its build scripts or proc macros. Prioritize time to feedback on cold, repeated and edited scans, bounded storage and memory, high signal and explicit coverage gaps. Use Clippy to check individual diagnostics, rust-analyzer libraries for selective semantic evidence, and public nagz behavior for performance and design comparisons. Exhaustive compatibility is outside this goal.
