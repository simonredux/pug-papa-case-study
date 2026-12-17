# pug-papa-case-study
Zero-to-one product case study, v1 launch tradeoffs, and architecture for Pug Papa.

# [Game Name] — Product Case Study

**Status:** Pre-Launch (Closed Testing Soon) · **[Coming Soon Page →](https://pugpapa.com)**  
*Note: Production source code is kept in a private repository. This repo documents the product strategy, v1 scope decisions, and system architecture.*

![Gameplay Preview or Title Card](assets/preview.png)

---

## The Problem & Target Player
- **Target Player:** `[Children and young adults]`
- **The Hook:** `[A first-person 3D hedge-maze game for the browser. Two black pugs, Alfie and Archie, have escaped into a maze inspired by Hampton Court in England. You have five minutes to find them, catch them, and walk them out before groundsman Tom locks the gates.]`

---

## v1 Launch Tradeoffs & Scope Decisions
To get a playable, high-craft v1 into user testing quickly, I made deliberate cuts around platform and feature scope:

- **Desktop-First Launch (Mobile Deferred):** Focused v1 exclusively on desktop browser controls and viewport ergonomics rather than compromising gameplay with rushed mobile touch controls. Mobile optimization is scoped for v2 post-testing.
- **Zero-Friction Entry:** `[e.g., Cut user accounts and authentication for v1 so testers can jump straight into gameplay in under 3 seconds.]`
- **Core Loop Over Meta-Progression:** `[e.g., Prioritized tight difficulty pacing and replayability over global leaderboards or unlockables.]`

---

## Architecture & AI Build Workflow
Built end-to-end using **Claude Code** and deployed on **Vercel**.

- **Core Stack:** `[Add your languages/frameworks here—e.g., HTML5 Canvas, TypeScript, Vanilla JS, CSS]`
- **Build Methodology:** Structured as a phased build in Claude Code—separating core state logic, rendering/UI polish, and difficulty tuning into discrete milestones.

```mermaid
flowchart LR
    A[Player Input] --> B[Game State & Logic Engine]
    B --> C[Difficulty & Scoring Rules]
    C --> D[Canvas / UI Renderer]
    D --> E[Vercel Edge Hosting]
