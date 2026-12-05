# C4 Level 3: Component, inside the two programs

This page zooms into each program that has meaningful internal structure. Both programs are
small, so each has one component diagram. The Background Prototype is one file, and its components
are groups of functions in that file. The Desert Scene has three source files.

## Background Prototype

```mermaid
flowchart TB
    gl["<b>OpenGL Library</b><br/>[External System]"]
    glut["<b>GLUT Library</b><br/>[External System]"]
    ppm[("<b>PPM Image File</b><br/>[Container: P6 file]")]
    subgraph bgBoundary ["Background Prototype [Container: game.cpp]"]
        clock["<b>Scroll Clock</b><br/>[Component: update]<br/>Advances the scroll in real time, with a speed ramp to a cap"]
        layers["<b>Scene Layers</b><br/>[Component: display, drawScrollingLayer]<br/>Draws the sky, cloud and ground layers as repeated tiles"]
        art["<b>Scene Art</b><br/>[Component: drawClouds, drawBrickLayer, drawPlatforms, drawBushes, drawFloatingBlocks]<br/>Draws the clouds, terrain, bushes and crates"]
        prims["<b>Drawing Primitives</b><br/>[Component: drawFilledRect, blobI, polyI, hash01]<br/>Shapes and a stable hash for jitter"]
        winput["<b>Window and Input</b><br/>[Component: main, reshape, keyboard]<br/>Window set-up, resize, ESC, SPACE, P, R"]
        dump["<b>Frame Dump</b><br/>[Component: writePPM]<br/>Reads the back buffer and writes a P6 file"]
    end

    glut -->|"Calls back for timer, redraw and keys<br/>[GLUT callbacks]"| winput
    winput -->|"Starts the timer that drives<br/>[GLUT timer]"| clock
    clock -->|"Requests a redraw of<br/>[glutPostRedisplay]"| layers
    layers -->|"Draws each part with<br/>[OpenGL calls]"| art
    art -->|"Builds shapes from<br/>[function calls]"| prims
    prims -->|"Issues drawing calls to<br/>[OpenGL API]"| gl
    winput -->|"Requests one frame and exit with --dump<br/>[function call]"| dump
    dump -->|"Writes the image to<br/>[binary file I/O]"| ppm

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class ppm c4container
    class clock,layers,art,prims,winput,dump c4component
    class gl,glut c4external
    style bgBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Scroll Clock | Component | C++ function `update` | Advances `scrollX` and `speed` from elapsed time, and reschedules itself every 16 ms | `Background/game.cpp` |
| Scene Layers | Component | C++ functions `display`, `drawScrollingLayer` | Draws the sky once, then the cloud layer at 0.35 times the ground speed, then the ground layer | `Background/game.cpp` |
| Scene Art | Component | C++ drawing functions | Clouds, brick ground, grass platforms, bushes and crates | `Background/game.cpp` |
| Drawing Primitives | Component | C++ helpers | Rectangles, circles, polygons, strokes and `hash01` | `Background/game.cpp` |
| Window and Input | Component | C++ functions `main`, `reshape`, `keyboard` | Parses `--dump` and `--scroll`, creates the window, handles resize and keys | `Background/game.cpp` |
| Frame Dump | Component | C++ function `writePPM` | Writes one frame to a P6 file | `Background/game.cpp` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| GLUT Library | Window and Input | Calls the keyboard, reshape and timer callbacks | GLUT callbacks |
| Window and Input | Scroll Clock | Starts the 16 ms timer | `glutTimerFunc` |
| Scroll Clock | Scene Layers | Requests a redraw | `glutPostRedisplay` |
| Scene Layers | Scene Art | Draws each part in its tile | Function calls |
| Scene Art | Drawing Primitives | Builds each shape | Function calls |
| Drawing Primitives | OpenGL Library | Sends vertices and colours | OpenGL API |
| Window and Input | Frame Dump | Writes one frame and exits, with `--dump` | Function call |
| Frame Dump | PPM Image File | Writes the P6 image | Binary file I/O |

## Desert Scene

```mermaid
flowchart TB
    gl["<b>OpenGL Library</b><br/>[External System]"]
    glut["<b>GLUT Library</b><br/>[External System]"]
    subgraph dsBoundary ["Desert Scene [Container: desert_scene.cpp, player.cpp]"]
        driver["<b>Scene Driver</b><br/>[Component: display, tick, keyboard, reshape, init]<br/>Draws each frame, advances time, handles keys"]
        elements["<b>Scene Elements</b><br/>[Component: drawSky, drawCloud, drawBird, drawHill, drawCactus, drawTumbleweed]<br/>Sky, sun, clouds, birds, hills, cacti, rocks, skull, tumbleweeds"]
        player["<b>Player</b><br/>[Component: player.cpp, API in player.h]<br/>Run cycle and jump physics; drawPlayer, playerUpdate, playerJump"]
        preview["<b>Player Preview</b><br/>[Component: main, built with PLAYER_DEMO]<br/>Stand-alone window for the player, with its own keys"]
    end

    glut -->|"Calls back for timer, redraw and keys<br/>[GLUT callbacks]"| driver
    driver -->|"Draws the scene with<br/>[function calls]"| elements
    driver -->|"Advances the run cycle with<br/>[playerUpdate]"| player
    driver -->|"Draws the player with<br/>[drawPlayer]"| player
    elements -->|"Issues drawing calls to<br/>[OpenGL API]"| gl
    player -->|"Issues drawing calls to<br/>[OpenGL API]"| gl
    preview -->|"Uses the same player code through<br/>[player.h]"| player

    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class driver,elements,player,preview c4component
    class gl,glut c4external
    style dsBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Scene Driver | Component | C++ functions | Draws the scene in `display`, advances time in `tick` (0.016 s per call), handles P, R and ESC, sets the 800 x 450 projection | `Running version/desert_scene.cpp` |
| Scene Elements | Component | C++ drawing functions | Sky, sun, wisp and cumulus clouds, birds, hills, grass, cacti, rocks, skull and tumbleweeds | `Running version/desert_scene.cpp` |
| Player | Component | C++ functions behind `player.h` | Run cycle, limbs, dress, landing puff and jump physics | `Running version/player.cpp`, `Running version/player.h` |
| Player Preview | Component | C++ `main`, only with `PLAYER_DEMO` defined | A 400 x 320 window that shows the player alone, with SPACE, P, R, + and - keys | `Running version/player.cpp` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| GLUT Library | Scene Driver | Calls the keyboard, reshape and timer callbacks | GLUT callbacks |
| Scene Driver | Scene Elements | Draws the background, scenery and obstacles | Function calls |
| Scene Driver | Player | Advances the run cycle each tick and draws the player | `playerUpdate`, `drawPlayer` |
| Scene Elements | OpenGL Library | Sends vertices and colours | OpenGL API |
| Player | OpenGL Library | Sends vertices and colours | OpenGL API |
| Player Preview | Player | Uses the same functions in a separate build | `player.h` |

The Scene Driver does not call the Player Preview, and the Player does not call the Scene Driver.
The scene can not jump: the SPACE line in `keyboard` is commented out, so `playerJump` is never
called from the scene.

No component diagram is drawn for the PPM Image File, because it is a single file written by one
function.

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Running version/player.h`
