# 5. Building block view

The purpose of this section is to show the repo's building blocks, from the two programs down
to their source files.

## Level 1: programs

The [C4 Level 2 page](../03-c4-model/02-container.md) shows the same blocks as a diagram.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Background Prototype | Single-file scrolling platformer scene | `Background/game.cpp`, `Background/Makefile` |
| Desert Scene | Desert scene with a running player | `Running version/desert_scene.cpp`, `Running version/player.cpp`, `Running version/player.h` |

The two programs do not call each other, and they share no files.

## Level 2: Background Prototype

All code is in `Background/game.cpp`. The [C4 Level 3 page](../03-c4-model/03-component.md#background-prototype)
shows the components as a diagram.

| Block | Responsibility | Main identifiers |
|-------|----------------|------------------|
| Canvas and scroll state | Maps art space to the 1200 x 700 canvas and holds the scroll offsets | `IX`, `IY`, `scrollX`, `speed`, `tileOriginX` |
| Drawing primitives | Rectangles, circles, polygons, strokes and rounded shapes; stable hash | `drawFilledRect`, `rectI`, `blobI`, `polyI`, `hash01` |
| Sky and clouds | Gradient sky and cloud layers, plus particles | `drawSky`, `drawClouds` |
| Terrain | Ground and two stepped platforms built from one `Slab` type | `Slab`, `drawBrickFace`, `drawGrassCap`, `drawPlatforms` |
| Bushes | Scalloped bush clusters | `drawBushes`, `drawBush` |
| Crates | Rivetted crates in three places | `drawCrate`, `drawFloatingBlocks`, `drawSmallBlocks` |
| Frame loop | Draws the sky, the cloud layer and the ground layer | `display`, `drawScrollingLayer` |
| Animation | Advances the scroll about every 16 ms | `update` |
| Window and input | Resize, keys and start-up | `reshape`, `keyboard`, `main` |
| Frame dump | Writes one frame to a PPM file | `writePPM` |

## Level 2: Desert Scene

| Block | File | Responsibility |
|-------|------|----------------|
| Scene driver | `Running version/desert_scene.cpp` | Draws the scene in `display`, advances time in `tick`, handles keys and window callbacks |
| Scene elements | `Running version/desert_scene.cpp` | Sky, sun, clouds, birds, hills, cacti, rocks, skull and tumbleweeds |
| Player | `Running version/player.cpp` | Run cycle, limbs, dress, jump physics and the public functions |
| Player API | `Running version/player.h` | Declares `playerUpdate`, `playerJump`, `drawPlayer`, `playerHeight` and `playerSetSpeed` |
| Player preview | `Running version/player.cpp` | A separate `main`, built only with `PLAYER_DEMO` defined |

```mermaid
flowchart TD
  Tick["tick timer"] --> PU["playerUpdate in player.cpp"]
  Tick --> Redraw["glutPostRedisplay"]
  Redraw --> Display["display in desert_scene.cpp"]
  Display --> Scene["Scene elements in desert_scene.cpp"]
  Display --> DP["drawPlayer in player.cpp"]
```

No code in `Running version/player.cpp` calls `Running version/desert_scene.cpp`. The scene
includes `Running version/player.h`.

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Running version/player.h`, `Background/Makefile`
