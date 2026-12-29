# pug-papa-case-study
Zero-to-one product case study, v1 launch tradeoffs, and architecture for Pug Papa.

# Pug Papa — Product Case Study

**Status:** Game Launched (December 26, 2026) · **[Pug Papa: a free hedge maze game with two runaway pugs](https://pugpapa.com)**  
*Note: Production source code is kept in a private repository. This repo documents the product strategy, v1 scope decisions, and system architecture.*

![Gameplay Preview and Website Card](preview.png)

---

## The Problem & Target Player
- **Target Player:** Children and young adults.
- **The Hook:** A first-person 3D hedge-maze game for the browser. Two black pugs, Alfie and Archie, have escaped into a maze inspired by Hampton Court in England. You have five minutes to find them, catch them, and walk them out before groundsman Tom locks the gates. The characters will appeal to a younger demographic.

---

## v1 Launch Tradeoffs & Scope Decisions
To get a playable, high-craft v1 into user testing quickly, I made deliberate cuts around platform and feature scope:

- **Desktop-First Launch (Mobile Deferred):** Focused v1 exclusively on desktop browser controls and viewport ergonomics rather than compromising gameplay with rushed mobile touch controls. Mobile optimization is scoped for v2 post-testing.
- **Zero-Friction Entry:** No download or payment required. A simple browser-first experience.
- **Core Loop Over Meta-Progression:** v1 is already robust and highly playable. Additional versions may include additional characters and some more engaging functionality but the core of the gameplay experience will not change drastically.

---

## Architecture & AI Build Workflow
Built end-to-end using **Claude Code** and deployed on **Vercel**.

- **Core Stack:** JavaScript.
- **Build Methodology:** Structured as a phased build in Claude Code—separating core state logic, rendering/UI polish, and difficulty tuning into discrete milestones.

---

## Validation & Next Milestones

- **Current Phase:** v1 of the game is launched with character polish and instrumentation underway.
- **What I'm Testing For:** Game completion and any difficulty drop-off points.
- **Next on Roadmap:** Incorporate tester feedback, tune balance, and scope mobile and tablet versions.
