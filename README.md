<div align="center">

# 0xing1

**AI Agent Workflows · MCP Tooling · WebGL / Three.js · Systems & Automation**

![Focus](https://img.shields.io/badge/Focus-AI%20Agent%20%26%20MCP-2c527a?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20C%2B%2B%20%7C%20JS%20%7C%20Three.js-0f766e?style=flat-square)
![Status](https://img.shields.io/badge/Open%20to-Engineering%20%26%20Collaboration-475569?style=flat-square)

</div>

---

## About

- Focusing on **AI Agent engineering**, **MCP service integration**, **interactive 3D visualization (WebGL / Three.js)**, and reliable automation pipelines.
- Heavy daily practitioner of coding agents (**Claude Code, Codex, Qoder, Trae**) for task decomposition, parametric scripting, cross-runtime verification, and debugging.
- Interested in verifiable engineering: isolation, graceful degradation, automated testing, and performance profiling.

---

## Selected Projects

### 1. AI-Assisted 3D Scientific Modeling Pipeline
> **Agent Orchestration & Automation**

- **MCP integration & troubleshooting**: Wired coding agents to Blender and FreeCAD via MCP; pinned Python 3.11 with `uvx` to isolate dependencies, resolved plugin discovery and PATH issues, and bound listeners strictly to `localhost:9876 / 9875`.
- **Parametric modeling & repair**: Built `bpy / bmesh` scripts for a 120° cutaway tokamak core model, fixing z-fighting endcaps (`0.16°` inset) and **359 hidden-mesh UVs** across **3,765 parts (10 subsystems, 880K+ faces)**; exported **19 STEP / STL / GLB** sets via `build123d`.
- **Web rendering optimization**: Merged scattered meshes into 10 hierarchical subsystem nodes for smooth browser inspection and offline 360° viewing.

### 2. JobSource — Direct-Source Recruitment Aggregator
> **Full-Stack & Operations** · Private source

- **Multi-source ingestion with safe pruning**: Aggregates **47 organizations / 89 sources / 3,153+ active listings** with a *"preserve stale data on failure, delist only after verified full crawl"* policy and 72h verification flags.
- **Node / Rust dual-run verification**: Migrated slow endpoints to a Rust collector using isolated temporary SQLite snapshots for record-by-record diffing (**147/147 exact match** in round 1; **P50/P95 reduced from 491/4,386ms to 438/3,229ms**; **224/225 batches zero-diff**; 33.4 MiB peak RSS).
- **Testing & ops**: **230 automated tests**, headless Chrome checks across 5 viewports (`1440px → 320px`), deployed on Linux with `systemd` and Cloudflare HTTPS.

### 3. ThreeEarth — 3D Global Environmental Monitoring
> **Frontend & Performance Optimization**

- **Pure-frontend WebGL globe**: Built an interactive 3D Earth with **Three.js / WebGL** fusing seismic (USGS), wildfire (NASA FIRMS), air quality (WAQI), and news feeds with layer toggles, raycast inspection, and timeout/no-key fallbacks.
- **Profiling & QA**: Verified backface marker culling (`dot < 0.05`) and radius layering, lifting **200+ concurrent markers** from **35fps to 45–60fps** alongside offline/timeout/multi-device testing.

---

## Tech Stack

| Area | Tools & Technologies |
| :--- | :--- |
| **AI & Agent** | `Claude Code` `Codex` `Qoder` `Trae` `MCP (Blender / FreeCAD)` `Workflow Automation` |
| **Languages & 3D** | `C / C++` `Python` `JavaScript` `HTML / CSS` `Node.js` `Three.js / WebGL` `bpy / bmesh` `build123d` |
| **Engineering & Ops** | `Git` `Linux (systemd)` `Docker` `Nginx` `Cloudflare` `SQLite` `Headless Chrome` |

---

## Highlights

- **3D & Agent Integration**: Built end-to-end MCP-driven CAD/DCC automation pipelines with reproducible validation scripts.
- **Algorithmic Foundations**: Competitive programming & data structures practice (`C / C++`).
- **Agent Exploration**: Hands-on workflow design across coding agents and no-code agent builders.
