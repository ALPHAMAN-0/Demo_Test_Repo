# ADR-0004: Build the prototype with GNU Make and OS detection

**Date**: 2026-08-07
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-08-07 is the date of the earliest evidence (the "Created" line in `Background/README.md`, which also says the Makefile is unchanged from the original).

## Context

The prototype must build on macOS, Linux and Windows through MSYS2 MinGW. The GLUT and OpenGL link flags differ by platform. `Background/Makefile` reads the output of `uname -s` and the `OS` variable to choose the link flags and the executable name (`game_macos`, `game_linux` or `game_windows.exe`). The `Background/README.md` says the Makefile does not work with MSVC. The current scene has no build file. Its README gives one `g++` command that uses macOS frameworks.

## Decision

The prototype uses GNU Make with OS detection and these targets: `all`, `run`, `debug`, `run-debug`, `clean`, `rebuild`, `help` and `info`. The current scene has no Makefile. It is built with the single `g++` command in `Running version/README.md`.

## Alternatives Considered

### Alternative 1: CMake
- **Pros**: Generates build files for several platforms.
- **Cons**: One more tool and more files.
- **Why not**: Not used in the repo (inferred).

### Alternative 2: One direct `g++` command for every platform
- **Pros**: Nothing to learn.
- **Cons**: Each platform needs different flags typed by hand.
- **Why not**: The Makefile already selects the flags per OS (inferred from the design).

### Alternative 3: Visual Studio project for Windows
- **Pros**: Native Windows tooling.
- **Cons**: Needs a separate project and separate code paths.
- **Why not**: Windows support is MSYS2 MinGW only, as `Background/README.md` states.

## Consequences

### Positive
- One `make` command builds the prototype on macOS and Linux, and on Windows in MSYS2.
- `make run` builds and starts the program.

### Negative
- The current scene is built another way, so there are two build styles.

### Risks
- The committed `Background/game.o` and `Background/game_macos` can be out of date with `Background/game.cpp`. `make clean` removes them locally, but nothing in the repo rebuilds them.
- If the OS is not recognised, the Makefile falls back to the executable name `game`.
