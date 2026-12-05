# 7. Deployment view

The purpose of this section is to show how the programs are built and run. Both run as desktop
applications. The repo has no server, container, hosting service or CI workflow.

## Build and run: Background Prototype

Run `make` in `Background/`. The Makefile picks the executable name from the OS.

| OS | Executable | Source of the choice |
|----|------------|----------------------|
| macOS (Darwin) | `game_macos` | `Background/Makefile` |
| Linux | `game_linux` | `Background/Makefile` |
| Windows (MSYS2) | `game_windows.exe` | `Background/Makefile` |
| Any other OS | `game` | Default in `Background/Makefile` |

Other targets: `make run`, `make debug`, `make run-debug`, `make clean`, `make rebuild`, `make help`
and `make info`.

Libraries needed, as stated in `Background/README.md`: Xcode command line tools on macOS,
`libglut` and OpenGL development packages on Linux, and MSYS2 MinGW with freeglut on Windows.

## Build and run: Desert Scene

The README gives one command, run from inside the `Running version` folder:

```bash
g++ desert_scene.cpp player.cpp -o game -framework OpenGL -framework GLUT
./game
```

This command uses macOS frameworks. The player preview is built separately with `-DPLAYER_DEMO`,
as the comment at the top of `Running version/player.cpp` says. That build has a `main` of its own.

## Deployment diagram

The [C4 deployment page](../03-c4-model/05-deployment.md) shows the build and run nodes.

## Committed build outputs

These files are in the repo and can be out of date with the source:

- `Background/game.o`
- `Background/game_macos`
- `Running version/game`
- `Running version/desert_scene`
- `Running version/player`

Their contents were not reviewed or run for these docs.

## Configuration

- **Environment variables:** none. The code reads no environment variables.
- **Command-line arguments:** the prototype only, `--dump <file>` and `--scroll <units>`.
- **Configuration files:** none.

**Evidence:** `Background/Makefile`, `Background/README.md`, `Running version/README.md`,
`Running version/player.cpp`, `Background/game.cpp`
