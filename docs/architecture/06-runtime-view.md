# 6. Runtime view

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

## Scenario 2: Background frame dump

Run with `--dump <file>`, the prototype writes one frame and exits. It reads the optional `--scroll <units>` value first.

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

## Scenario 3: Running version tick and pause

The current scene runs its own timer. Pressing P flips a flag that stops the time step.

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

Space does not start a jump in this flow. The keyboard handler in `Running version/desert_scene.cpp` has the call commented out.
