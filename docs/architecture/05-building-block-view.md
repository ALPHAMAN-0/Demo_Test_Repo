# 5. Building block view

## Level 1: programs

```mermaid
flowchart TD
  BG["Background prototype"]
  RV["Running version"]
  LIB["GLUT and OpenGL libraries"]
  BG --> LIB
  RV --> LIB
```

The two programs do not call each other, and they share no files.

| Block | Responsibility | Source path |
|---|---|---|
| Background prototype | Single-file scrolling platformer scene | `Background/game.cpp`, `Background/Makefile` |
| Running version | Desert scene with a running player | `Running version/desert_scene.cpp`, `Running version/player.cpp`, `Running version/player.h` |

## Level 2: Background prototype

All code is in `Background/game.cpp`. The sections below follow the order of the file.

| Block | Responsibility | Main identifiers |
|---|---|---|
| Canvas and scroll state | Maps art space to the 1200 x 700 canvas and holds the scroll offsets | `IX`, `IY`, `scrollX`, `speed`, `tileOriginX` |
| Drawing primitives | Rectangles, circles, polygons, strokes and rounded shapes; stable hash | `drawFilledRect`, `rectI`, `blobI`, `polyI`, `hash01` |
| Sky and clouds | Gradient sky and four cloud layers, plus particles | `drawSky`, `drawClouds` |
| Terrain | Ground and two stepped platforms built from one `Slab` type | `Slab`, `drawBrickFace`, `drawGrassCap`, `drawPlatforms` |
| Bushes | Scalloped bush clusters | `drawBushes`, `drawBush` |
| Crates | Rivetted crates in three places | `drawCrate`, `drawFloatingBlocks`, `drawSmallBlocks` |
| Frame loop | Draws the sky, the cloud layer and the ground layer | `display`, `drawScrollingLayer` |
| Animation | Advances the scroll about every 16 ms | `update` |
| Window and input | Resize, keys and start-up | `reshape`, `keyboard`, `main` |
| Frame dump | Writes one frame to a PPM file | `writePPM` |

## Level 2: Running version

| Block | File | Responsibility |
|---|---|---|
| Scene driver | `Running version/desert_scene.cpp` | Draws the scene in `display`, advances time in `tick`, handles keys and window callbacks |
| Scene elements | `Running version/desert_scene.cpp` | Sky, sun, clouds, birds, hills, cacti, rocks, skull and tumbleweeds |
| Player | `Running version/player.cpp` | Run cycle, limbs, dress, jump physics and the public functions |
| Player API | `Running version/player.h` | Declares `playerUpdate`, `playerJump`, `drawPlayer`, `playerHeight` and `playerSetSpeed` |
| Player preview | `Running version/player.cpp` | Separate `main` built only with `PLAYER_DEMO` defined |

```mermaid
flowchart TD
  Tick["tick timer"] --> PU["playerUpdate in player.cpp"]
  Tick --> Redraw["glutPostRedisplay"]
  Redraw --> Display["display in desert_scene.cpp"]
  Display --> Scene["Scene elements in desert_scene.cpp"]
  Display --> DP["drawPlayer in player.cpp"]
```

No dependencies run from `Running version/player.cpp` to `Running version/desert_scene.cpp`. The scene includes `Running version/player.h`.
