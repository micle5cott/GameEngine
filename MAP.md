# MAP.md — Visual Design Status & Coverage Map

**Document Status:** Living Visual Tracker  
**Last Updated:** November 27, 2026  
**Repository:** `https://github.com/micle5cott/GameEngine`

This file visualizes the entire engine scope so you can immediately see what is **concrete**, what is **partially defined**, and what has **not been discussed yet**. GitHub renders the Mermaid diagram below natively.

---

## 1. Visual Architecture & Readiness Map

```mermaid
flowchart TB
    classDef locked fill:#1b4332,stroke:#52b788,stroke-width:2px,color:#ffffff
    classDef partial fill:#7f4f24,stroke:#f4a261,stroke-width:2px,color:#ffffff
    classDef untouched fill:#2b2d42,stroke:#8d99ae,stroke-width:2px,stroke-dasharray: 5 5,color:#e0e1dd

    subgraph LEGEND["Status Legend"]
        L1["GREEN = Concrete / Locked"]:::locked
        L2["AMBER = Concept Set / Open Questions"]:::partial
        L3["DASHED GRAY = Not Talked About Yet"]:::untouched
    end

    ROOT["Universal AAA Roblox Engine<br/>('Engine-Inside-an-Engine')"]:::locked

    subgraph DELIVERY["1. Packaging & Studio Delivery"]
        D1["Creator Store Plugin + Dockable UI"]:::locked
        D2["Dynamic Top-10 Genre Feel Profiles<br/>(JSON Feed + Offline Fallback)"]:::locked
        D3["Bundled Runtime Payload<br/>(Local Clone + ChangeHistoryService)"]:::locked
        D4["4-Tab Studio Widget<br/>(Setup, Presets, Inspector, Profiler)"]:::partial
        D5["Plugin Auto-Update & Place Migration Flow"]:::untouched
    end

    subgraph LAYERS["2. Four Universal Foundation Layers"]
        F1["Layer 1: Kinesthetics & Camera Rig<br/>(Coyote Time, Curves, Springs)"]:::partial
        F2["Layer 2: Semantic Events & Juice<br/>(Decoupled Presentation Packs)"]:::partial
        F3["Layer 3: Atmosphere & Spatial Audio<br/>(Lighting Profiles, Occlusion, Reverb)"]:::partial
        F4["Layer 4: Zero-Friction Plumbing<br/>(Session State, Checkpoints, UI)"]:::partial
    end

    subgraph CORE["3. Engine-Grade Runtime Standards"]
        C1["Client Prediction & Server Reconciliation"]:::partial
        C2["Frame-Budget & Memory Governance<br/>(--!strict, @native, Parallel Luau Actors)"]:::partial
        C3["Non-Destructive Compatibility<br/>(Standard R6/R15 Avatars & Instances)"]:::partial
        C4["Canonical World State & State Contracts"]:::partial
        C5["Built-In Diagnostics & Live Profiler"]:::partial
        C6["Luau Primary + Optional AOT C++ Pipeline"]:::locked
    end

    subgraph UNTOUCHED["4. Subsystems Not Talked About Yet"]
        U1["Exact Module Folder Tree & Bootstrap Order"]:::untouched
        U2["Network Serialization & Remote/Buffer Protocol"]:::untouched
        U3["DataStore / Persistence Layer & Schema Versioning"]:::untouched
        U4["Input Abstraction (Keyboard, Gamepad, Touch/Mobile)"]:::untouched
        U5["Camera Collision, First/Third-Person & Lock-On Rules"]:::untouched
        U6["Combat / Hitbox / Projectile / Vehicle Primitives"]:::untouched
        U7["UI Framework / HUD Primitives & Theme Tokens"]:::untouched
        U8["Security, Anti-Exploit Validation & Sanity Rules"]:::untouched
        U9["Automated Testing, Benchmarking & CI Pipeline"]:::untouched
        U10["Starter Lenses / Demo Places & Creator Docs"]:::untouched
    end

    ROOT --> DELIVERY
    ROOT --> LAYERS
    ROOT --> CORE
    ROOT --> UNTOUCHED
