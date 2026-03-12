# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file interactive 3D garage door installation training simulator. The entire application lives in `index.html` — HTML, CSS, and JavaScript are all embedded in one file. No build system, no dependencies to install, no tests to run.

## Running

Open `index.html` directly in a browser. No server required (Three.js is loaded via CDN).

## Architecture

The app is a gamified training tool that teaches the correct order and techniques for residential garage door installation through an 8-step interactive sequence.

### Key Sections in index.html (in order)

1. **CSS styles** (lines ~7-80) — Dark-themed UI with Barlow font, intro overlay, header stats, side panel, choice buttons, feedback toasts, and scorecard layout.

2. **HTML structure** (lines ~81-100) — `#intro-overlay` (start screen), `#header` (score/step tracking), `#progress-bar`, `#main` split into `#canvas-wrap` (Three.js) and `#side-panel` (quiz/info).

3. **Three.js scene setup** (lines ~100-160) — Scene, camera, lighting, OrbitControls, and garage environment (walls, floor, ceiling, shelves, workbench). Uses importmap for Three.js modules from CDN.

4. **Parts geometry** (lines ~170-235) — Factory functions (`mkTrack`, `mkPanel`, `mkHTrack`) that build installable 3D components. Each part has staging position (on garage floor) and final installed position. Ghost meshes show target locations.

5. **Game data** (lines ~239-260) — `STEPS[]` array defines 8 installation steps (tracks → panels 1-4 → horizontal tracks → torsion spring → opener). Each step has tool quiz questions, wrong-answer explanations, and pro-tip facts. `DECISIONS[]` array defines the "what to install next" quiz. Answer choices are shuffled on load.

6. **State machine & UI** (lines ~265-283) — States: `DECIDE` → `TOOL` → `INSTALL` → `FACT` → (next step or `SCORECARD`). `renderPanel()` builds side-panel HTML based on current state. Scoring: +15 for correct order, +10 for correct tool, max 25 per step (200 total).

7. **3D interaction** (lines ~287-296) — Raycaster click detection for installing parts. Parts pulse green when awaiting installation, animate from staging to final position on click.

8. **Render loop** (lines ~301-303) — Handles animations, pulsing effects, ghost transparency oscillation.

### Installation Step Order (domain knowledge)

Vertical Tracks → Bottom Panel → Panel #2 → Panel #3 → Top Panel → Horizontal Tracks → Torsion Spring → Garage Door Opener

### Materials Dictionary

`M` object (around line 110) maps part types to Three.js materials: `panel`, `track`, `spring`, `opener`, `frame`, plus ghost variants (`pGhost`, `tGhost`, `sGhost`, `oGhost`).

## Key Constants

- `DW`/`DH` — Door width/height (feet)
- `GW`/`GD`/`GH` — Garage width/depth/height
- `HTL` — Horizontal track rail length
- `pH` — Panel height (DH/4)
