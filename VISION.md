# VISION.md — Universal AAA Roblox Framework ("GameEngine")

**Document Status:** Living Concept Specification  
**Last Updated:** November 27, 2026  
**Target Repository:** `https://github.com/micle5cott/GameEngine`  
**Primary Runtime Target:** Roblox Luau (with optional external build-time transpilation pathways evaluated separately)

---

## 1. Core Thesis: An "Engine-Inside-an-Engine" Middleware Foundation

Default Roblox experiences start on a generic, toy-like baseline: rigid humanoid movement, flat water and lighting, laggy or client-trusting replication, ad-hoc sound emitters, and unthrottled scripts that struggle on lower-end hardware. Building something with the weight, responsiveness, and polish of a flagship studio title—such as *Sea of Thieves* or *Cyberpunk 2077*—requires solving deep engineering problems long before gameplay content can shine.

This project designs a **universal, drag-and-drop middleware foundation** for Roblox that upgrades the underlying substrate of a game immediately upon import. Rather than shipping a rigid single-genre template or a bundle of unrelated toy kits, the framework establishes a high-craft, performant, non-destructive runtime layer that scales from tiny prototype obbies to large-scale multiplayer worlds.

---

## 2. The Universal Value Floor ("100 Robux Minimum" Principle)

To succeed across the entire creator ecosystem, the framework must deliver **clear, immediate proportional value** before a creator builds custom systems—worth at least a 100-Robux entry threshold for every kind of developer:

* **Small / Solo Creators (e.g., a 3-stage obby):** Immediate tactile upgrade without writing complex code. Crisp movement feel, coyote time, jump buffering, responsive landing feedback, clean checkpoint/state plumbing, and cohesive lighting/audio presets turn a basic obstacle course into something that feels snappy and polished on day one.
* **Large / Studio Teams (e.g., *Sea of Thieves* or *Cyberpunk 2077* scale):** Immediate architectural leverage. Deterministic client-predicted physics with server reconciliation, versioned world state sync, multi-threaded performance governance, decoupled semantic event/cue routing, and clean extension hooks prevent rewrites as complexity grows.

---

## 3. Four Universal Foundation Layers

Regardless of genre, almost every interactive 3D game relies on four shared layers:

### Layer 1: Game Feel & Kinesthetics
Replaces default floaty, uniform locomotion with tunable kinematics and camera responsiveness:
* Coyote time, jump buffering, acceleration/deceleration curves, friction decay, and momentum conservation.
* Camera rig dynamics including spring physics, damping, FOV punch, and directional tilt.
* Scales from tight arcade platforming to weighted tactical or cybernetic movement via configuration profiles rather than code rewrites.

### Layer 2: Sensory Feedback ("Juice") & Semantic Routing
Separates *what happened* in simulation from *how the world reacts*:
* Systems emit semantic events (such as surface impacts, state transitions, or interactions) carrying context like velocity, material, and position.
* Swappable presentation layers map those events to spatial audio, particles, screen shake, and haptics—allowing distinct visual and audio identities without altering core simulation logic.

### Layer 3: Living Atmosphere & Spatial Acoustics
Elevates environment presence and audio clarity out of the box:
* Cohesive lighting, color grading, fog, and post-processing profiles with smooth transitions.
* Spatial audio management featuring acoustic occlusion/filtering concepts, reverb zones, and voice prioritization so critical cues remain readable during busy moments.

### Layer 4: Zero-Friction Plumbing
Handles recurring multiplayer and session pitfalls cleanly:
* Reliable session/state persistence and clean join/reconnect synchronization.
* Responsive client-side handling paired with server-authoritative validation where security matters.
* Predictable state transitions and clean UI state management.

---

## 4. Engine-Grade Standards (The Roblox HQ Benchmark)

To stand out not merely as a helpful asset, but as foundational architecture worthy of serious engineering scrutiny at Roblox:

1. **Client Prediction & Server Reconciliation:** Smooth, low-latency local responsiveness for movement, physics objects, or interactions while preserving server authority and exploit resistance.
2. **Frame-Budget & Memory Governance:** Object pooling, distance/visibility throttling, orphan cleanup, strict Luau typing, `buffer`/`vector` math where profitable, targeted `@native` / `--!native` hot paths within memory/code-size limits, and Parallel Luau (`Actor`s / `:ConnectParallel()` / `SharedTable`s) to protect frame times across mobile and desktop hardware.
3. **Native-Feeling Studio Ergonomics:** Works naturally with Roblox Studio workflows—using attributes, tags, inspectors, and clear configuration surfaces rather than forcing creators to dig through dozens of tangled scripts. Dynamic Top-10 Genre Feel Profiles: Tab 2 of the Studio plugin dynamically ranks and displays the Top 10 most actively developed/played Roblox genres via a lightweight, data-only JSON manifest (with local plugin:GetSetting caching and offline fallback), mapping each trending genre to a customizable Feel Profile so creators always start with up-to-date market context and tuned kinesthetics.
4. **Non-Destructive Compatibility:** Augments standard Roblox instances, avatars, accessories, and existing Studio conventions rather than breaking backward compatibility or clobbering standard objects.
5. **Canonical World State & State Contracts:** Versioned world state synchronization for late joiners/reconnects, plus explicit state/action rules (what states block, require, or cancel others) to eliminate stuck states and race conditions.
6. **Built-In Diagnostics & Profiling:** Visibility into frame-time costs, replication activity, and runtime anomalies during development without heavy production overhead.

---

## 5. Preserving Distinct Game Identity ("No Same-Game Syndrome")

A universal foundation fails if every game built with it feels like a clone. Identity is protected by separating **invariant engine mechanics** from **expressive configuration and hooks**:
* **Invariant Core:** Physics stability, replication safety, state contracts, and performance budgets remain disciplined and predictable.
* **Expressive Surface:** Feel profiles, curve parameters, presentation packs, and capability hooks let creators define unique pacing, tone, and custom mechanics.
* **Contrasting Starter Lenses:** Demonstrating the same core runtime across contrasting setups (such as precision platforming, heavy action/combat, or naval/open-space movement) proves adaptability without lock-in.

---

## 6. Language & Translator Stance (Luau vs. C++)

* **Primary Runtime:** Strictly typed Luau designed for Roblox's sandboxed runtime, native code generation on supported targets (`--!native` / `@native`), and multi-threaded execution (`Actor`s).
* **C++ / External Languages:** Arbitrary raw C++ binaries cannot run directly inside Roblox's sandbox. Translating C++ works only as an **ahead-of-time (AOT) compilation/transpilation pipeline** (such as compiling to an intermediate representation/WebAssembly and emitting Luau with marshaling bindings). While technically possible for specialized logic, marshaling overhead, memory model differences, and toolchain friction make native Luau the primary foundation, with external transpilation kept as an optional experimental path rather than a core drag-and-drop requirement.

---

## 7. Repository & Workflow Principles

* Plain-text Markdown specifications stored in Git (`micle5cott/GameEngine`) serve as the permanent source of truth across sessions.
* Wild brainstorming stays separated from settled architectural rules until trade-offs are vetted.
* Decision records and status trackers keep progress transparent and auditable as planning advances into implementation.
