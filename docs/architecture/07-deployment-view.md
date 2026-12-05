# 7. Deployment view

The programs run as desktop applications. There is no server, container, hosting service or CI workflow in the repo.

## Build and run: Background prototype

Run `make` in `Background/`. The Makefile picks the executable name from the OS.

| OS | Executable | Source of the choice |
|---|---|---|
| macOS (Darwin) | `game_macos` | `Background/Makefile` |
| Linux | `game_linux` | `Background/Makefile` |
| Windows (MSYS2) | `game_windows.exe` | `Background/Makefile` |
| Any other OS | `game` | Default in `Background/Makefile` |

Other targets: `make run`, `make debug`, `make run-debug`, `make clean`, `make rebuild`, `make help` and `make info`.

Libraries needed, as stated in `Background/README.md`: Xcode command line tools on macOS, `libglut` and OpenGL development packages on Linux, and MSYS2 MinGW with freeglut on Windows.

## Build and run: Running version

The README gives one command, run from inside the `Running version` folder:

```bash
g++ desert_scene.cpp player.cpp -o game -framework OpenGL -framework GLUT
./game
```

This command uses macOS frameworks. The player preview is built separately with `-DPLAYER_DEMO`, as stated in the comment at the top of `Running version/player.cpp`.

## Deployment diagram

```mermaid
flowchart LR
  Src1["Background source and Makefile"] -- "make" --> Exe1["game_macos or game_linux or game_windows.exe"]
  Src2["Running version source"] -- "g++ command" --> Exe2["game"]
```

## Committed build outputs

These files are in the repo and can be out of date with the source:

- `Background/game.o`
- `Background/game_macos`
- `Running version/game`
- `Running version/desert_scene`
- `Running version/player`

## Configuration

- **Environment variables**: none. The code reads no environment variables.
- **Command-line arguments**: the prototype only, `--dump <file>` and `--scroll <units>`.
- **Configuration files**: none.
