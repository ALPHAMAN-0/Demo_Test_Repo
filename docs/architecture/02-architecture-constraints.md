# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|---|---|
| C++11 (`-std=c++11`) | `Background/Makefile` |
| Legacy OpenGL immediate mode (`glBegin` and `glEnd`) | `Background/code.md`, `Running version/desert_scene.cpp` |
| GLUT or freeglut for the window, input and timer | `Background/game.cpp`, `Running version/desert_scene.cpp` |
| macOS frameworks in the Running version build (`-framework OpenGL -framework GLUT`) | `Running version/README.md` |
| Windows build only through MSYS2 MinGW, not MSVC | `Background/README.md` |
| No package manifest and no third-party libraries | Repo root listing |
| No database, network calls or external services | All source files read |

## Organisational constraints

Not applicable: the repo states no team, budget, schedule or release process.

## Conventions

- Each program lives in its own top-level folder with its own README ([ADR-0003](../adr/0003-keep-two-implementations-separate.md)).
- One folder name, `Running version`, contains a space. Paths to it must be quoted in shell commands.
- Build outputs are committed next to the source: `Background/game.o`, `Background/game_macos`, `Running version/game`, `Running version/desert_scene` and `Running version/player`. The root `.gitignore` lists only `node_modules`.
- Art and geometry are authored in code. The repo has no image or texture loading at run time.
