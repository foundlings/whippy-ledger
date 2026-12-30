id: 046y1xspv
kind: epic
title: Supply trusted prebuilt proc macros and generated inputs
parent: 
needs: 
labels: 
owner: 
priority: 3
created: 2026-12-27T04:21:37Z
---
Define how an isolated, opt-in worker can consume authenticated precomputed expansion data and generated inputs. Require compatible provenance and explicit unavailable outcomes. Never load or execute inspected procedural macros or build scripts.

Review point

Before accepting any input, review provenance, toolchain compatibility and isolation. Require a bounded child with one compatible artifact and refusal controls for missing, tampered and incompatible data.
