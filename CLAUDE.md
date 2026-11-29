# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JavaScript Tetris (HTML5 Canvas). No dependencies, no build step, no tests, no linter. README and UI text are in Spanish.

## Running

- Open `index.html` directly, or serve statically: `python3 -m http.server 8000` then visit `http://localhost:8000`.

## Architecture

Three files: `index.html` (canvas `#board` 300×600, `#next-canvas` 120×120, HUD spans, `#overlay`), `style.css`, and `game.js` (all logic, loaded as a classic script, not a module).

`game.js` details worth knowing:

- **State is module-level globals** (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, …) declared on one line and reset in `init()`. Functions read/mutate them directly; `collide()` reads the global `board`.
- **Board** is a `ROWS×COLS` 2D array; `0` = empty, `1–7` = piece type index into `COLORS`/`PIECES` (index 0 is `null`). Piece shapes embed their own type index as the cell value, so a cell value is both occupancy and color.
- **Game loop**: `requestAnimationFrame(loop)` accumulates `dropAccum` and applies gravity when it reaches `dropInterval`. Pausing/ending cancels the frame (`cancelAnimationFrame(animId)`); resuming in `togglePause()` re-calls `loop` and resets `lastTime`. `init()` cancels any existing frame before starting a new one.
- **Piece flow**: `lockPiece()` → `merge()` → `clearLines()` (updates score/level/`dropInterval`) → `spawn()` (promotes `next`, game over if the new piece collides immediately).
- **Rotation**: `rotateCW` plus simple horizontal wall kicks `[0,-1,1,-2,2]` in `tryRotate()`; no SRS, no vertical kicks. Randomizer is uniform random (no 7-bag).
- **Scoring/speed**: `LINE_SCORES × level`; soft drop +1/cell, hard drop +2/cell; level = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)` ms.
- **Input**: single `keydown` listener using `e.code` (arrows, `KeyX` rotate, `Space` hard drop, `KeyP` pause). Cell size is `BLOCK = 30` and must stay consistent with the canvas dimensions in `index.html`.
