# QUESTIONS.md — Open Design & Architecture Questions

**Document Status:** Active Backlog  
**Last Updated:** November 27, 2026  
**Repository:** `https://github.com/micle5cott/GameEngine`

Use this file to track unresolved questions, trade-offs, and edge cases before locking in `ARCHITECTURE.md` or writing runtime code.

---

## 1. Scope & Positioning Questions

1. **Universal Concept vs. Roblox-First Implementation:** Should the specification frame the architecture in universal engine terms while treating Roblox Luau as the primary implementation target, or keep every concept strictly tied to Roblox APIs and Luau idioms from day one?
2. **Minimum Viable Slice Strategy:** Should the first playable proof-of-concept build **one focused vertical slice** (for example, kinesthetic movement + semantic feedback + profiler metrics on a test place) or **thin baseline implementations across all four universal layers**?
3. **Creator Pricing & Packaging Model:** How should the "100 Robux minimum value" benchmark translate into distribution, versioning, updates, and Creator Store model/plugin packaging over time?
4. **External Language / C++ Transpiler Priority:** Is a C++-to-Luau build pipeline worth prototyping later as an optional power-user add-on, or should it remain explicitly out of scope so core engineering stays focused on native Luau?

---

## 2. Gameplay, Feel & Genre Edge Cases

5. **Moving Platforms, Vehicles & Relative Velocity:** How should characters stand, walk, jump, and interact on fast-moving or rotating surfaces (obby moving parts, trains, ships, or vehicles) without jitter, desync, or physics glitches?
6. **Preventing "Same-Game Syndrome":** Which exact parameters belong in data/feel profiles versus core code so an obby, a shooter, an RPG, and a naval game each feel authentic without duplicating core systems?
7. **State & Action Conflicts:** How should overlapping states (e.g., sprinting, mid-air, stunned, ragdolled, interacting, or using an ability) declare rules so characters never get stuck in invalid states?
8. **Non-Destructive Avatar & World Compatibility:** How does the framework upgrade movement, physics, and world objects without breaking standard Roblox avatars, accessories, or existing place hierarchies?

---

## 3. Networking, Performance & Studio UX Questions

9. **Client Prediction & Server Reconciliation Boundaries:** Which actions and physics states should be predicted locally on the client, and how should server reconciliation handle rollbacks or corrections smoothly?
10. **Canonical World State Sync:** How should stateful world objects and dynamic environments synchronize for players who join mid-session or reconnect after network drops?
11. **Frame-Budget & Multi-Threading Strategy:** Where do Parallel Luau `Actor`s, spatial culling, object pooling, `buffer`/`vector` math, and memory cleanup yield the biggest frame-time gains—and how do we avoid overusing `--!native` past native code-size limits?
12. **Spatial Audio & Atmosphere Ergonomics:** How can lighting/atmosphere profiles and spatial sound occlusion/reverb work cleanly across indoor and outdoor spaces while respecting audio/CPU budgets?
13. **Studio Drag-and-Drop Experience:** What should the exact first 5 minutes look like for a creator dropping the framework into an empty place—which tags, attributes, presets, or inspector tools should exist right away?
14. **Diagnostics & Profiling Scope:** What runtime metrics and debug views should be surfaced during development, and how is diagnostic overhead kept minimal in live experiences?

---

## 4. Decision Log Prompts (To Promote Into `DECISIONS/`)

* Which state/event communication pattern will serve as the backbone across modules?
* How will module dependencies be restricted to prevent circular references?
* What versioning and migration rules will govern breaking or non-breaking framework updates?
