# C4 Deployment: how the programs are built and run

This supplementary diagram shows where the containers are built and run. The repo has no server,
hosting service or CI workflow, so both programs run as desktop applications on a developer's
machine.

```mermaid
flowchart LR
    subgraph devBuild ["Developer machine [Deployment node: build with make or g++]"]
        mk["<b>Build step</b><br/>[Container: GNU Make or g++]<br/>Compiles and links the source"]
    end
    subgraph devRun ["Developer machine [Deployment node: desktop OS with OpenGL and GLUT]"]
        bgI["<b>Background Prototype</b><br/>[Container: game_macos, game_linux or game_windows.exe]"]
        drI["<b>Desert Scene</b><br/>[Container: game]"]
    end
    bgArt["<b>Background executable</b><br/>[Artifact: built by make]"]
    drArt["<b>Desert Scene executable</b><br/>[Artifact: built by the g++ command]"]

    mk -->|"Produces<br/>[make]"| bgArt
    mk -->|"Produces<br/>[g++ with -framework flags on macOS]"| drArt
    bgArt -->|"Runs as<br/>[local process]"| bgI
    drArt -->|"Runs as<br/>[local process]"| drI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class mk,bgI,drI c4container
    class bgArt,drArt c4artifact
    style devBuild fill:none,stroke:#444444
    style devRun fill:none,stroke:#444444
```

Legend: a dashed white box is a build artifact (an executable). It is not a running container.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Build step | Container | GNU Make (`Background/Makefile`) or `g++` (`Running version/README.md`) | Compiles and links each program |
| Background executable | Artifact | `game_macos`, `game_linux`, `game_windows.exe` or `game` | Built by `make`; the name depends on the OS |
| Desert Scene executable | Artifact | `game` | Built by the one-line `g++` command in the README |
| Background Prototype | Container | Native executable | Runs on the developer's desktop |
| Desert Scene | Container | Native executable | Runs on the developer's desktop |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Build step | Background executable | Produces the executable | `make` |
| Build step | Desert Scene executable | Produces the executable | `g++ desert_scene.cpp player.cpp -o game` |
| Background executable | Background Prototype | Runs as a process | Local process |
| Desert Scene executable | Desert Scene | Runs as a process | Local process |

## Environments

| Environment | How it is reached | Evidence |
|-------------|-------------------|----------|
| Developer machine (macOS) | `make` or the `g++` command, then the executable | `Background/README.md`, `Running version/README.md` |
| Developer machine (Linux) | `make`, produces `game_linux` | `Background/Makefile` |
| Developer machine (Windows, MSYS2 MinGW) | `make`, produces `game_windows.exe` | `Background/README.md` |

Production hosting is not applicable: the repo describes no hosted environment.

**Evidence:** `Background/Makefile`, `Background/README.md`, `Running version/README.md`
