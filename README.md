# F-16 Fighter

**A wave-based 2D aerial shooter that runs entirely in the browser — one HTML file, zero dependencies, no build step.**

## The Problem

Most JavaScript game tutorials split code across multiple files, bundlers, and frameworks — making it hard to share or deploy. The constraint here was the opposite: make a fully playable game in a single file anyone can open directly in a browser.

## What It Does

You pilot an F-16 through escalating enemy waves. Fire your cannon (Space) or limited missiles (M), survive incoming fighters, and rack up a kill score. The game features:

- Smooth 60 FPS canvas rendering with a scrolling starfield background
- A HUD with health bar, missile count, cannon heat gauge, score, and wave counter
- Particle explosion effects on kills and hits
- Wave-based enemy spawning with increasing difficulty
- Keyboard controls (WASD or arrow keys)

## My Role

Solo, written in a single session with Claude as a coding assistant. I directed the design decisions: game loop architecture, enemy behavior, the heat mechanic that prevents cannon spam, and the HUD layout.

## Tech Stack

`HTML5` · `Canvas API` · `Vanilla JavaScript` · *(single file, zero dependencies)*

## The Hard Part

Fitting a complete game — physics, AI, particle system, renderer, input handler, state machine, and HUD — into a single self-contained file while keeping the code readable enough to iterate on. The game loop uses `requestAnimationFrame` with frame-delta timing so it runs consistently regardless of display refresh rate. Enemy movement uses simple homing with a speed cap so they're challenging but not instant.

## Outcome

A fully playable game that opens directly from the filesystem with no server, no install, and no internet connection needed. Good for sharing as a single file attachment.

## How to Play

Open `f16_game.html` in any modern browser and click **LAUNCH**.

| Key | Action |
|-----|--------|
| WASD / Arrow Keys | Move |
| Space | Fire Cannon (heat-limited) |
| M | Fire Missile (5 per game) |
