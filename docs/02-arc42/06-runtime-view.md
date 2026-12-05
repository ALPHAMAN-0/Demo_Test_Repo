# 6. Runtime view

The purpose of this section is to show the three flows that matter most at run time: the
prototype's frame loop, the prototype's frame dump, and the desert scene's timer and pause.

## Scenario 1: Background frame loop

The prototype starts, then redraws and scrolls about 60 times per second.

```mermaid
sequenceDiagram
  participant User
  participant Main as main
  participant GLUT
  participant Update as update
  participant Display as display
  User->>Main: start the program
  Main->>GLUT: create window and register callbacks
  Main->>GLUT: schedule first timer tick
  GLUT->>Update: timer fires
  Update->>Update: advance scroll by real elapsed time
  Update->>GLUT: request redraw and schedule next tick
  GLUT->>Display: redraw
  Display->>Display: draw sky, cloud layer, ground layer
  Display->>GLUT: swap buffers
```

Notable points: `update` reads `glutGet(GLUT_ELAPSED_TIME)`, so the scroll speed does not depend on
the frame rate. The speed grows by `ACCEL` (2.0 units per second) up to `MAX_SPEED` (320), in
`Background/game.cpp`.

## Scenario 2: Background frame dump

Run with `--dump <file>`, the prototype writes one frame and exits. It reads the optional
`--scroll <units>` value first.

```mermaid
sequenceDiagram
  participant User
  participant Main as main
  participant Display as display
  participant File as PPM file
  User->>Main: run with --dump and optional --scroll
  Main->>Main: store dump path and start offset
  Main->>Display: first redraw
  Display->>Display: draw one frame
  Display->>File: read back buffer and write P6 image
  Display->>User: exit with status 0
```

Notable points: `writePPM` reads the back buffer after `glFlush()`, and returns without a message
if the buffer allocation or the file open fails (see [§8](08-crosscutting-concepts.md)).

## Scenario 3: Desert Scene tick and pause

The desert scene runs its own timer. Pressing P flips a flag that stops the time step and the
player's animation.

```mermaid
sequenceDiagram
  participant Tick as tick
  participant Player as playerUpdate
  participant GLUT
  participant Display as display
  participant Keys as keyboard
  Tick->>Tick: if not paused add 0.016 to time
  Tick->>Player: advance run cycle and jump physics
  Tick->>GLUT: request redraw and schedule next tick
  GLUT->>Display: redraw scene and player
  Keys->>Keys: P toggles pause
```

Space does not start a jump in this flow. The keyboard handler in `Running version/desert_scene.cpp`
has the call commented out. The player preview (`PLAYER_DEMO`) does bind SPACE to a jump.

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`
