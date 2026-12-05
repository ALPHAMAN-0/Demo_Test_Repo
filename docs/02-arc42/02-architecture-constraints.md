# 2. Architecture constraints

The purpose of this section is to list the limits the code and its build set, so a change
respects them.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| C++11 (`-std=c++11`) | `Background/Makefile` (`CXXFLAGS`). The desert scene is built without a language flag (`Running version/README.md`) |
| Warnings: `-Wall -Wextra` | `Background/Makefile`. `Background/code.md` says the program "builds clean" (not verified here) |
| Legacy OpenGL immediate mode (`glBegin` and `glEnd`) | `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp` |
| GLUT or freeglut for the window, input and timer | `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp` |
| macOS frameworks in the desert scene build (`-framework OpenGL -framework GLUT`) | `Running version/README.md` |
| The desert scene includes `GLUT/glut.h` on non-Windows systems | `Running version/desert_scene.cpp`, `Running version/player.cpp` |
| Windows build only through MSYS2 MinGW, not MSVC | `Background/README.md` |
| No package manifest and no third-party libraries | Repo root listing: no `package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml` or similar |
| No database, network calls or external services | All source files read: no sockets, HTTP or database calls |

## Organisational constraints

Not applicable: the repo states no team, budget, schedule or release process. The `README.md`
at the repo root has only a title.

## Conventions

- Each program lives in its own top-level folder with its own README ([ADR-0003](../04-adr/0003-keep-two-implementations-separate.md)).
- The folder name `Running version` contains a space. Quote the path in shell commands.
- Build outputs are committed next to the source: `Background/game.o`, `Background/game_macos`,
  `Running version/game`, `Running version/desert_scene` and `Running version/player`. The root
  `.gitignore` lists only `node_modules`.
- Art and geometry are written in code. The programs load no images, textures or sound files.
- Helper functions that appear in more than one file are either `static` or not. For example,
  `drawRect` is a plain function in `Running version/desert_scene.cpp` and `static` in
  `Running version/player.cpp`.

**Evidence:** `Background/Makefile`, `Background/README.md`, `Running version/README.md`,
`Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`, `.gitignore`
