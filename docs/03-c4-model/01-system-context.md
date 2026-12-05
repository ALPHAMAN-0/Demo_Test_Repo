# C4 Level 1: System Context, the OpenGL Scene Demos repo

This diagram shows the repo as one system, the two people who use it and the two libraries it
calls. It is for everyone who reads the docs.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the demos and reads the code"])
    maint(["<b>Maintainer</b><br/>[Person]<br/>Builds, edits the source and the docs"])
    demos["<b>OpenGL Scene Demos</b><br/>[Software System]<br/>Two desktop programs that draw 2D scenes"]
    gl["<b>OpenGL Library</b><br/>[External System]<br/>Draws shapes with immediate-mode calls"]
    glut["<b>GLUT Library</b><br/>[External System]<br/>Provides the window, keyboard input and timer"]

    learner -->|"Runs and controls with the keyboard<br/>[window and key events]"| demos
    maint -->|"Builds with make or a g++ command<br/>[GNU Make, g++]"| demos
    demos -->|"Draws every frame using<br/>[OpenGL API]"| gl
    demos -->|"Creates the window and reads keys using<br/>[GLUT API]"| glut

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maint c4person
    class demos c4system
    class gl,glut c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Not applicable | Runs the two programs and reads how the scenes are drawn |
| Maintainer | Person | Not applicable | Builds the programs and keeps the source and docs current |
| OpenGL Scene Demos | Software system | C++, OpenGL, GLUT | The repo: the Background Prototype and the Desert Scene |
| OpenGL Library | External system | OpenGL API (immediate mode) | Draws all shapes; no shaders or buffers are used |
| GLUT Library | External system | GLUT or freeglut | Window, keyboard callbacks, timers and buffer swap |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | OpenGL Scene Demos | Runs and controls the programs | Keyboard and window events |
| Maintainer | OpenGL Scene Demos | Builds the programs | GNU Make (`Background/Makefile`) or a `g++` command (`Running version/README.md`) |
| OpenGL Scene Demos | OpenGL Library | Draws every frame | OpenGL API |
| OpenGL Scene Demos | GLUT Library | Creates the window, reads keys, schedules the timer | GLUT API |

The system has no network, database or account. The only file it can write is the optional
PPM image of the Background Prototype (see [Level 2](02-container.md)).

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Background/Makefile`, `Running version/README.md`
