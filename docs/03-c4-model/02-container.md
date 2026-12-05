# C4 Level 2: Container, inside the OpenGL Scene Demos repo

This diagram zooms into the system. It shows the two programs, the image file one of them can
write, and the libraries they call. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    maint(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["OpenGL Scene Demos [Software System]"]
        bg["<b>Background Prototype</b><br/>[Container: C++11 program]<br/>Draws and scrolls a platformer scene"]
        dr["<b>Desert Scene</b><br/>[Container: C++ program]<br/>Draws an animated desert scene with a running player"]
        ppm[("<b>PPM Image File</b><br/>[Container: P6 image file]<br/>One frame, written only with --dump")]
    end
    gl["<b>OpenGL Library</b><br/>[External System]"]
    glut["<b>GLUT Library</b><br/>[External System]"]

    learner -->|"Keys and window events<br/>[GLUT]"| bg
    learner -->|"Keys and window events<br/>[GLUT]"| dr
    maint -->|"Builds with make<br/>[GNU Make, g++]"| bg
    maint -->|"Builds with one g++ command<br/>[g++]"| dr
    bg -->|"Draws with immediate-mode calls<br/>[OpenGL API]"| gl
    dr -->|"Draws with immediate-mode calls<br/>[OpenGL API]"| gl
    bg -->|"Creates window, reads keys, schedules timer<br/>[GLUT API]"| glut
    dr -->|"Creates window, reads keys, schedules timer<br/>[GLUT API]"| glut
    bg -->|"Writes one frame on --dump<br/>[binary file I/O]"| ppm

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maint c4person
    class bg,dr,ppm c4container
    class gl,glut c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Not applicable | Runs and controls the programs |
| Maintainer | Person | Not applicable | Builds the programs |
| Background Prototype | Container | C++11, GNU Make build, OpenGL, GLUT (`Background/game.cpp`) | Draws the platformer scene, scrolls it, and optionally writes one frame |
| Desert Scene | Container | C++, OpenGL, GLUT (`Running version/desert_scene.cpp`, `Running version/player.cpp`) | Draws the desert scene and the running player |
| PPM Image File | Data store | P6 binary image on the local disk | Holds one frame written by `--dump`. Not read back by either program |
| OpenGL Library | External system | OpenGL API | Draws shapes |
| GLUT Library | External system | GLUT or freeglut | Window, input and timer |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Background Prototype | Controls the scroll with SPACE, P, R and ESC | GLUT keyboard callback |
| Learner | Desert Scene | Controls the animation with P, R and ESC | GLUT keyboard callback |
| Maintainer | Background Prototype | Builds the executable for the current OS | GNU Make, `Background/Makefile` |
| Maintainer | Desert Scene | Builds the executable with one command | `g++`, `Running version/README.md` |
| Background Prototype | OpenGL Library | Draws each frame | OpenGL API |
| Desert Scene | OpenGL Library | Draws each frame | OpenGL API |
| Background Prototype | GLUT Library | Creates the window and the timer | GLUT API |
| Desert Scene | GLUT Library | Creates the window and the timer | GLUT API |
| Background Prototype | PPM Image File | Writes one frame and exits, only with `--dump <file>` | Binary file I/O (`fopen`, `fwrite`) |

The two containers do not call each other and share no files.

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Background/Makefile`, `Running version/README.md`
