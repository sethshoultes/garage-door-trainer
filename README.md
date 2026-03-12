# Garage Door Installation Training Simulator

Interactive 3D training app that teaches the correct order and techniques for residential garage door installation.

**[Try it live](https://sethshoultes.github.io/garage-door-trainer/)**

## What It Does

Guides you through all 8 steps of a garage door installation in a 3D garage environment:

1. **Vertical Tracks** — Mount jamb brackets and track rails
2. **Bottom Panel** — Set and level the first panel (lift cable attachment point)
3. **Panel #2** — Stack and hinge the second section
4. **Panel #3** — Stack third section, check track alignment
5. **Top Panel** — Install with top roller brackets for the track curve
6. **Horizontal Tracks** — Hang from ceiling with angle iron and perforated straps
7. **Torsion Spring** — Wind with proper steel winding bars (safety-critical step)
8. **Garage Door Opener** — Mount and verify safety reverse sensors

Each step has three phases:
- **Decision** — Choose the correct next component to install (+15 pts)
- **Tool Selection** — Pick the right tool for the job (+10 pts)
- **3D Installation** — Click the glowing part to install it in the scene

## Tech

Single `index.html` file — no build step, no dependencies to install. Uses [Three.js](https://threejs.org/) via CDN for 3D rendering.

## Running Locally

Open `index.html` in a browser.
