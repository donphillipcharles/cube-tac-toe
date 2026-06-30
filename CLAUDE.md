# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

Single-file web app: everything lives in `index.html` (~596 lines) — HTML, CSS, and JavaScript all embedded with no build step, no dependencies, and no package manager.

To preview: open `index.html` directly in a browser, or run:
```
python3 -m http.server 3738
```
and visit `http://localhost:3738`.

## Architecture

All code is in one `<script>` block in `index.html`, divided into these sections:

1. **Cube state** — `cube` is a `6×9` array of `null | 'X' | 'O'`. Face indices: `U=0 D=1 F=2 B=3 L=4 R=5`. Sticker indices 0–8 are row-major (top-left when facing that face).

2. **Cube moves** — `applyMove(cube, move)` returns a new cube. Each of the 6 face functions (`doU`, `doD`, `doF`, `doB`, `doL`, `doR`) calls `rotateFaceCW` on the face stickers then permutes the 3 adjacent edge rows/columns. Prime moves are implemented as three CW applications. All 18 standard moves (`U U' U2 D D' D2 …`) are supported.

3. **Win check** — `checkWinner(cube)` scans all 8 lines on all 6 faces. Returns `{player, face, line}` or `null`.

4. **3D geometry** — Cube is a unit cube (±1 on each axis). Camera sits at `z = +CAM` looking toward the origin, so `F` face (`z=+1`) is nearest. Key constants: `CAM=7`, `SCALE=105`. Rotation is `Ry * Rx` via `rotMat(rotX, rotY)`. Back-face culling: face visible when `mv(rm, faceNormal)[2] > 0.01`.

5. **Projection** — `proj(p)` uses `dz = CAM - p[2]` (NOT `CAM + p[2]`). This is critical: `CAM - p[2]` makes near faces (large `p[2]`) appear larger (convex), while `CAM + p[2]` inverts perspective and makes the cube look hollow/concave.

6. **Rendering** — Face-by-face painter's algorithm. Visible faces are sorted ascending by face-center z (back→front). For each face: draw the black background quad first, then all 9 sticker quads on top. This guarantees correct depth ordering for a convex object without per-sticker z-sorting. Sticker quads are in `STICKERS[face][idx]`. `canvas._hitList` is rebuilt each frame for click/hover testing.

7. **Drag input** — `rotY -= dx * 0.007` (note: subtraction, not addition). Adding instead of subtracting inverts the horizontal drag direction, making the cube feel like it rotates backwards. Vertical: `rotX += dy * 0.007`.

8. **Face colors** — `FACE_COLORS = [white, yellow, green, blue, orange, red]` maps to `[U, D, F, B, L, R]`. Stickers use their face color as the base; win stickers turn yellow; hover shows `#ddf4ff`. X/O marks are drawn with a white outline and dark fill (blue for X, dark red for O) so they're legible on any face color.

9. **Shading** — Fixed light direction `[0.4, 1.0, 0.3]` in object space. Shade formula: `0.35 + 0.65 * max(0, dot/LLEN)`, giving a range of 0.35–1.0 across faces. Stronger contrast is needed because all stickers are white — shading is the only visual depth cue.

9. **Game flow** — `gameState.phase` is either `'place'` or `'rotate'`. After placing a mark, the move buttons become active. Win is checked only after the rotation completes (`doMove`), not immediately after placement. `winResult` is module-level and used by `render()` to highlight the winning line in yellow.

## Key Invariants

- `cube` is never mutated directly — `applyMove` clones it first.
- `makeStickerQuads` in the code is dead code (switch only handles case 0 with wrong vertices); the real sticker geometry is in the `STICKERS` array built by the loop below it.
- `BG_VERTS[f]` vertices must all lie on the correct face plane (e.g. all `y=+1` for face U). Wrong vertices break the face-by-face painter's algorithm.
- Drag direction and projection sign must stay consistent: `rotY -=` and `dz = CAM - p[2]`.
